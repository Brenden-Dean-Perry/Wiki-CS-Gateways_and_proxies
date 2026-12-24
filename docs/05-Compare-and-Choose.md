[← Gateways, Proxies, and Load Balancers](../README.md) | [Previous: NGINX in Practice](04-NGINX.md) | [Next: Azure Gateways vs an Internal Reverse Proxy →](06-Azure-vs-Internal-Reverse-Proxy.md)

# Compare and Choose

> **In short:** choose by the job you need done, and start with the simplest thing that does it. Most small systems need one reverse proxy and nothing else.

## Quick answers

| I want to... | Start with |
| --- | --- |
| Put HTTPS in front of one app | Reverse proxy, such as Caddy or NGINX |
| Keep running when a server fails | Load balancer with two or more servers |
| Send `/api` and `/images` to different places | Reverse proxy or L7 load balancer |
| Balance a database, game, or other non-HTTP traffic | L4 load balancer |
| Give partners keys and monthly limits | API gateway |
| Control what our servers may reach on the internet | Forward proxy or outbound firewall |
| Speed up a public site for users worldwide | Content delivery network (CDN) |

## Side by side

L4 and L7 are explained on the [load balancer page](02-Load-Balancers.md#two-kinds-layer-4-and-layer-7).

| | Forward proxy | Reverse proxy | L4 load balancer | L7 load balancer | API gateway |
| --- | --- | --- | --- | --- | --- |
| **Works for** | Clients | Servers | Servers | Servers | API owner |
| **Reads HTTP** | Yes, but only the host name for HTTPS unless it inspects TLS | Yes | No | Yes | Yes |
| **Useful with one server** | Not applicable | Yes | Rarely | Rarely | Yes |
| **Picks among servers** | No | Can | Its main job | Its main job | Can |
| **Knows who the caller is** | Often, by user or IP | By IP or basic checks | By IP only | By IP or cookie | Yes: key, token, plan |
| **Changes the request** | Sometimes | Headers and paths | No | Headers and paths | Headers, paths, and bodies |
| **Refuses with** | Error page | HTTP status or close | Drop or reset | HTTP status or close | HTTP status such as `401` or `429` |
| **Work per request** | Medium | Medium | Lowest | Medium | Highest |
| **Example** | Squid | NGINX | Azure Load Balancer | Azure Application Gateway | Azure API Management |

### How they overlap

```mermaid
flowchart TB
    RP["Reverse proxy<br/>answers on behalf of servers"]
    RP --> L7["Also chooses among identical servers:<br/>L7 load balancer"]
    RP --> AG["Also knows callers, plans, and API versions:<br/>API gateway"]
    RP --> WAF["Also looks for attack patterns:<br/>web application firewall"]
    L4["L4 load balancer<br/>may not be a proxy at all"]
```

L7 load balancers, API gateways, and **web application firewalls (WAFs)** are reverse proxies with a specialty. The L4 load balancer stands apart because a pass-through one never ends the client's connection.

## Which one do I need?

```mermaid
flowchart TD
    Q1{Controlling traffic<br/>going OUT from your network?}
    Q1 -->|Yes| FP[Forward proxy or<br/>outbound firewall]
    Q1 -->|No| Q2{Is it HTTP?}
    Q2 -->|No| L4[L4 load balancer]
    Q2 -->|Yes| Q3{Need per-caller keys, quotas,<br/>versions, or a developer portal?}
    Q3 -->|Yes| AG[API gateway]
    Q3 -->|No| Q4{More than one<br/>server for the same job?}
    Q4 -->|Yes| L7[L7 load balancer]
    Q4 -->|No| RP[Reverse proxy]
```

The chart gives a starting point, not a single final answer. The jobs combine: an API gateway usually has several servers behind it, so it balances load too. Moving from a reverse proxy to a load balancer is often a few lines in the same tool.

## Common arrangements

**Small app.** One NGINX or Caddy in front of one app server gives you HTTPS, caching, and limits.

**Typical web app.** Two reverse proxies (in case one fails) sharing one address, with several app servers behind them.

**Large public API.** Each layer removes a different kind of unwanted traffic:

```mermaid
flowchart LR
    C[Clients] --> E[Edge network<br/>floods, caching]
    E --> W[L7 balancer and WAF<br/>attack patterns]
    W --> G[API gateway<br/>tokens, quotas]
    G --> L[Internal balancer] --> S[Services]
```

Every layer adds delay, cost, and another place to look when something breaks. Remove any layer whose job you can't name.

## Alternatives

Sometimes the answer is none of the above.

| Alternative | How it works | Good when | Limits |
| --- | --- | --- | --- |
| **DNS round robin** | One name returns several IP addresses | Very simple needs | Clients cache answers, and basic DNS keeps sending people to dead servers |
| **Client-side load balancing** | The caller has the server list and picks one, as gRPC clients can | Internal services that need low delay | Every client needs the logic, so it doesn't suit browsers |
| **Service mesh** | Small proxies beside your services handle internal calls | Many internal services | Heavy to run, and not a front door |
| **Content delivery network (CDN)** | Copies of content are served near users | Static files, global users | Less help for personal or changing data |
| **Message queue** | Callers leave work to be done later, and servers take it at their own pace | Work that doesn't need an instant answer | The caller must handle a delayed result |
| **Platform's built-in front end** | Azure App Service, Container Apps, and similar already include a load-balancing proxy | One app on a managed platform | Fewer controls |

The message queue is easy to overlook. A load balancer *pushes* work at servers even when they are busy, while a queue lets servers *pull* work when ready, so a spike becomes a delay instead of an outage.
