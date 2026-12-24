[← Gateways, Proxies, and Load Balancers](../README.md) | [Next: Load Balancers →](02-Load-Balancers.md)

# Forward and Reverse Proxies

> **In short:** a proxy is a go-between. A **forward** proxy works for the people asking. A **reverse** proxy works for the servers answering.

A **proxy** communicates on someone else's behalf. Instead of one connection from client to server, there are two: client to proxy, and proxy to server. Everything passes through the middle, so the proxy can inspect it, change it, **cache** it (keep a copy to reuse), or refuse it.

It is like a personal assistant who makes calls for you. "Forward" and "reverse" only tell you whose assistant it is.

## Forward proxy: acts for the client

```mermaid
sequenceDiagram
    participant C as Laptop
    participant P as Forward proxy
    participant S as news.example
    C->>P: GET http://news.example/today
    P->>P: Is this site allowed?
    P->>S: GET /today (from the proxy's address)
    S-->>P: 200 OK
    P-->>C: 200 OK
```

This shows a plain, unencrypted request. The server sees the proxy's address, not the laptop's. The client usually **knows** about the proxy, because its settings point there. A **transparent proxy** is the exception: the network redirects traffic to it without any client settings.

**HTTPS changes what it can see.** HTTPS is HTTP protected by **TLS** (Transport Layer Security), the encryption behind the padlock in a browser. For an HTTPS site, the client asks the proxy to `CONNECT news.example:443`, and the proxy opens a tunnel and passes encrypted data through without reading it. It knows the host name but not the path or content. To see more, it must perform **TLS inspection**: decrypt with its own certificate, which every client must be set up to trust, then encrypt again. That is powerful and sensitive, because the proxy can then read everything.

**Used for:** controlling and logging outbound traffic from an office or a server network, giving many machines one known outbound address, and caching downloads such as packages.

**Examples:** Squid, Zscaler, and Azure Firewall's application rules, which do a similar job for outbound HTTP(S).

| Pros | Cons |
| --- | --- |
| One place to control and log outbound traffic | Every client must be configured, or traffic redirected |
| Hides internal addresses | Sees little of HTTPS without TLS inspection |
| Caching can save bandwidth | TLS inspection raises privacy concerns and breaks some apps |

## Reverse proxy: acts for the server

```mermaid
sequenceDiagram
    participant C as Client
    participant P as Reverse proxy
    participant A as App server (private)
    C->>P: GET https://shop.example.com/orders/42
    P->>P: Decrypt TLS, check limits, pick a server
    P->>A: GET /orders/42 plus X-Forwarded-For
    A-->>P: 200 OK
    P-->>C: 200 OK (encrypted)
```

The client believes the proxy *is* the website. DNS for `shop.example.com` points at it, and the client needs no special settings.

**Used for:**

| Job | What happens |
| --- | --- |
| **TLS termination** | The proxy decrypts HTTPS, so certificates (the files that prove a site's identity) live in one place. Traffic can be encrypted again on the way to the server (**end-to-end TLS**) |
| Routing | `/orders` goes to one service and `/images` to another, behind one host name |
| Caching | Repeated answers are served without touching the app |
| Compression | Responses are shrunk before being sent |
| Buffering | The proxy absorbs slow clients, so an app worker isn't tied up while a phone on a weak signal downloads a page |
| Protection | Bad requests are refused before they reach the app ([page 7](07-Dropping-and-Blocking-Requests.md)) |

**Examples:** NGINX, HAProxy, Envoy, Caddy, Traefik, Apache HTTP Server, IIS with Application Request Routing, and YARP, a .NET library for building your own.

| Pros | Cons |
| --- | --- |
| App servers stay private | One more **hop** (stop on the way). The added delay is usually small within one network |
| Shared concerns are handled once | A single point of failure unless you run at least two |
| Servers can change without clients noticing | The app sees the proxy's IP address unless headers are set up ([page 8](08-Running-Them-Safely.md#trusting-forwarded-headers)) |
| Can shield a slow app with caching and buffering | Its limits and timeouts can surprise you, for example on large uploads |

## Forward vs reverse at a glance

| | Forward proxy | Reverse proxy |
| --- | --- | --- |
| Works for | Clients | Servers |
| Sits near | The clients' network | The servers' network |
| Who sets it up | The client's organization | The server's organization |
| Hides | The client from the server | The server from the client |
| Typical rule | "Staff can't visit gambling sites" | "`/api` goes to the API servers" |

**A common misunderstanding:** a VPN is not a forward proxy. A VPN (virtual private network) moves a device's network traffic, whatever program it comes from, into another network. A forward proxy handles individual requests or connections for programs that use it.
