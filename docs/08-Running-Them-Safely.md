[← Gateways, Proxies, and Load Balancers](../README.md) | [Previous: Dropping and Blocking Requests](07-Dropping-and-Blocking-Requests.md) | [Next: Glossary →](09-Glossary.md)

# Running Them Safely

> **In short:** most production problems come from five things: trusting headers anyone can fake, timeouts in the wrong order, too many retries, no backup instance, and misread error codes.

You can skip this page until you are about to go live.

## Trusting forwarded headers

Behind a proxy, the app sees the *proxy's* IP address. Proxies pass the original details in headers:

| Header | Meaning |
| --- | --- |
| `X-Forwarded-For` | A list of addresses. Each proxy can add the address that connected to it, so the original client should be first |
| `X-Forwarded-Proto` | Whether the client used `http` or `https` |
| `X-Forwarded-Host` | The host name the client asked for |
| `Forwarded` | The official standard combining all three (RFC 7239), less widely used |

**Anyone can send these headers.** NGINX's `$proxy_add_x_forwarded_for` *adds to* what the client sent. A client at `127.0.0.1` that sends `X-Forwarded-For: 6.6.6.6` produces:

```text
X-Forwarded-For: 6.6.6.6, 127.0.0.1
```

An app that believes the first value has been fooled, along with any rate limit or IP rule built on it. To be safe:

1. The **outermost** proxy replaces the header with the real address, as the [NGINX page](04-NGINX.md) does.
2. The app accepts these headers only from proxies it knows. In ASP.NET Core, list them in `KnownProxies` or `KnownIPNetworks` in the forwarded headers options.
3. When several of your own proxies add to the list, read it from the **right** and skip the addresses you know are yours. The first unknown one is the client. Everything to the left of it could be fake.

**A related surprise:** if `X-Forwarded-Proto` is missing, the app may think a visitor who used HTTPS used HTTP. It then redirects them to HTTPS again and again, and the browser reports "too many redirects."

## Timeouts

Each hop has its own timeout. Generally, an **outer** layer should wait slightly longer than the one inside it, so the inner layer can report a proper error:

```mermaid
flowchart LR
    C["Client<br/>30 s"] --> P["Proxy<br/>20 s"] --> A["App<br/>15 s"] --> D["Database query<br/>10 s"]
```

If the proxy gives up first, the user sees an error while the app keeps working on an answer nobody will receive.

**Idle connections work the other way round.** The app should keep an idle connection open slightly *longer* than the proxy does. Otherwise the app may close it just as the proxy sends a request on it, which causes rare and puzzling `502` errors.

## Retries can multiply

If three layers each try three times, one failing request becomes 3 × 3 × 3 = **27** attempts against a backend that is already in trouble. Retry at one layer only, wait longer between attempts with some randomness, and retry only **idempotent** requests, meaning those that are safe to repeat. `GET` is. A `POST` that charges a card isn't, unless the app can recognize a repeat.

## Don't let it be the single point of failure

Run at least two instances. Options include a **virtual IP** that moves to a standby when the active machine fails (Keepalived does this), an L4 load balancer in front of several L7 proxies, or a managed service spread over availability zones. Check that the survivors can carry the full load: two proxies at 70% can't cover for each other.

## What the error codes mean

| Code | Who usually sent it | Likely cause | Look at |
| --- | --- | --- | --- |
| `400` | Proxy | Malformed request, or headers too large | Cookie size |
| `401` / `403` | Gateway, WAF, or app | Bad token, or a rule matched | WAF and gateway logs |
| `413` | Proxy | Upload over the size limit | Body size setting |
| `429` | Gateway or proxy | Rate limit | Whether the key is really per user |
| `499` | NGINX log only | The client gave up waiting | Slow backend |
| `502` | Proxy | Backend refused the connection, closed it early, or sent something invalid. NGINX and Azure Application Gateway also use it when no healthy server is left | Is the app running? Are health checks passing? |
| `503` | Proxy or app | Overload, maintenance, or a limit. HAProxy uses it when no healthy server is left | Load and health checks |
| `504` | Proxy | Backend didn't answer in time | Slow queries, firewall rules, timeout settings |
| Timeout, no code | Firewall or NSG | Packets dropped silently | Network rules |

**How fast it failed is a useful clue.** We tested NGINX in front of three kinds of broken backend:

| Backend | Result | Time |
| --- | --- | --- |
| Nothing running on that port | `502` | Under 1 ms |
| Accepts the connection, never answers | `504` | 2 s, the read timeout we set |
| Never completes the connection | `504` | 2 s, the connect timeout we set |

A **fast** failure means something actively said no, so check that the app is running. A **slow** failure means silence. Either the app is stuck, or a firewall is dropping the traffic. To tell those two apart, connect to the app directly from the proxy's machine.

To find which layer answered, check the `Server` response header, then follow one **request ID** through every log. Have the outermost layer create the ID and every layer pass it on.

## Checklist

**Security**

- [ ] App servers accept traffic only from the proxy or gateway
- [ ] Forwarded headers are replaced at the outermost layer
- [ ] Unknown host names are refused
- [ ] Certificates renew automatically, and something alerts you if they don't
- [ ] The proxy's admin page isn't public

**Protection**

- [ ] Limits are set for body size, header time, request rate, and connections
- [ ] The WAF has moved from detection to prevention mode
- [ ] Blocked requests return `429` or `403`, not `500`

**Reliability**

- [ ] At least two instances, and one can carry the full load
- [ ] Health checks test the server itself, not shared dependencies
- [ ] Only one layer retries
- [ ] You have switched off a server on purpose and watched what happened

**Visibility**

- [ ] Logs show the client address, backend chosen, status, and time taken
- [ ] Alerts exist for rising `5xx` and `429` rates

## Sources

- [Troubleshooting `502` errors in Azure Application Gateway](https://learn.microsoft.com/azure/application-gateway/application-gateway-troubleshooting-502)
