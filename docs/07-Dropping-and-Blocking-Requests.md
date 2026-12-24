[← Gateways, Proxies, and Load Balancers](../README.md) | [Previous: Azure Gateways vs an Internal Reverse Proxy](06-Azure-vs-Internal-Reverse-Proxy.md) | [Next: Running Them Safely →](08-Running-Them-Safely.md)

# Dropping and Blocking Requests

> **In short:** refuse unwanted requests as early as you can. A request refused at the front door never uses an app thread or a database connection. Use broad, cheap checks first and precise ones later.

## Why refusing early saves resources

Think of a busy restaurant. Turning someone away at the door costs a few seconds. Turning them away after they are seated, have ordered, and their food is cooked costs far more.

A request is the same. It passes through stages, and **the costs add up**: a request refused at stage 4 has already used stages 1 to 3, but it never uses 5 to 7.

```mermaid
flowchart TD
    A["Stage 1: Packet arrives<br/>uses bandwidth"] --> B["Stage 2: Connection opens<br/>uses a little memory"]
    B --> C["Stage 3: Encryption is set up<br/>uses CPU"]
    C --> D["Stage 4: Headers are read<br/>uses a little CPU"]
    D --> E["Stage 5: Token is checked<br/>uses CPU, sometimes a lookup"]
    E --> F["Stage 6: Body is read, inspected<br/>uses memory and CPU"]
    F --> G["Stage 7: App does the work<br/>uses threads, database"]
```

| Stage | What can refuse here | What it knows | What refusing here saves |
| --- | --- | --- | --- |
| 1. Packet | Firewall, Azure NSG (an allow and deny list), flood protection | Address and port | Everything after the packet itself |
| 2. Connection | Connection limits | Address | Encryption work and everything after |
| 3. Encryption | Unknown host name | Host name | Reading HTTP and everything after |
| 4. Headers | IP and path rules, rate limits | Host, path, headers | Token checks, upload, app |
| 5. Token | Gateway: `401` or `403` | Who the caller is | Upload and app |
| 6. Body | Size limit, WAF | The full content | App and database |
| 7. App | Overload protection: `503` | Everything | Only what is left of the work |

The order varies by product. For example, Azure Application Gateway's WAF reads the whole body before anything behind it can check a token.

There is a trade-off. An early stage knows little: a firewall sees only an address. A late stage knows more, but by then you have paid for the earlier ones. That is why real systems check at several stages.

**What refusing can't save:** the bandwidth the request used to reach you. If a flood fills your internet link, only something *in front of* that link can help, such as Azure Front Door or a flood protection service. A flood from many machines at once is called a **distributed denial-of-service (DDoS)** attack.

## Four ways to say no

| Method | What the client sees | Cost to you | Best for |
| --- | --- | --- | --- |
| **Drop** (discard silently) | Nothing, until it times out | Lowest | Known-bad addresses, closed ports |
| **Reset or close** | An immediate connection error | Very low | Malformed or unknown traffic |
| **Deny with a status** | `403`, `429`, and so on | Low: a small response | Real clients that can correct themselves |
| **Tarpit** (delay, then deny) | A slow failure | Holds a connection open on *your* side | Rarely worth it |

HAProxy supports all four, which makes the difference easy to see:

```haproxy
timeout tarpit 3s   # in the defaults section

http-request deny deny_status 429 if { path /deny }
http-request reject               if { path /reject }
http-request tarpit deny_status 429 if { path /tarpit }
http-request silent-drop          if { path /silent }
```

| Path | What `curl` reported | Time |
| --- | --- | --- |
| `/deny` | `429` | Under 1 ms |
| `/reject` | Empty reply, connection closed | Under 1 ms |
| `/tarpit` | `429` | 3.0 s |
| `/silent` | Nothing. `curl` gave up at its own 8 s limit | 8.0 s |

With `silent-drop`, HAProxy forgets the connection while the client keeps waiting. That leaves the waiting on the other side, although an attacker with special tools can simply not wait. The bigger catch is that any firewall between the two also still believes the connection is open and keeps tracking it, so your own firewall can fill up.

**Don't silently drop real users.** A client that gets no answer often tries again, and nobody can tell a blocked request from a network fault. A `429` with a `Retry-After` header tells a well-behaved client to slow down.

## The tools, stage by stage

### Stages 1 to 2: packets and connections

- **Firewall and NSG rules** discard by address and port before any program sees the packet.
- **SYN cookies** handle a **SYN flood**. A SYN is the first message of a new TCP connection, and in this attack someone sends many and never finishes any of them. The operating system normally stores a record for each half-open connection. With SYN cookies it encodes that record in its reply instead, and stores nothing until the client proves it is real.
- **Connection limits** cap how many connections one address may hold.
- **DDoS protection** from a large network is the only answer when the flood is bigger than your internet link.

### Stages 3 to 4: encryption and headers

- **Reject unknown host names** while encryption is being set up (the **TLS handshake**) with NGINX's `ssl_reject_handshake`.
- **Header timeouts** stop **Slowloris**, an attack that opens many connections and sends headers a few bytes at a time to keep each one busy. NGINX's `client_header_timeout` and HAProxy's `timeout http-request` close them.
- **Block by address, path, or method** as soon as the headers are known.

### Stage 5: token

- **Token checks** at the gateway stop anonymous callers before any app code runs.

### Stage 6: body

- **Size limits** stop large uploads. When the request announces its size in the `Content-Length` header, the proxy can refuse as early as stage 4, before reading the upload.
- **WAF rules** look for attack patterns such as **SQL injection** (hiding database commands in input). They cost CPU for every request, including good ones, so put cheap checks in front of them.

### Stage 7: the app

- **Load shedding** means refusing some work on purpose when overloaded, so that the rest succeeds. It is better to serve 800 of 1,000 users well than to time out on all of them.
- **Circuit breaker:** after repeated failures from a backend, stop calling it for a while and fail at once. This saves the caller's threads and gives the backend room to recover.

## Rate limiting

A **rate limit** needs a **key** (who is being counted), a **limit**, and a method for counting:

| Method | How it counts | Trade-off |
| --- | --- | --- |
| **Fixed window** | Counts per clock period, then starts again from zero | Simplest, but allows a double burst at the edge of a period |
| **Sliding window** | Counts over the last N seconds at any moment | Fairer, slightly more to store |
| **Token bucket** | Tokens refill at a steady rate, and each request spends one | Allows short bursts, limits the average |
| **Leaky bucket** | Requests fill a bucket that drains steadily | Smooths traffic, and can delay instead of refuse |

**The double burst:** with a fixed window of 5 requests per 10 seconds, a client can send 5 at second 9.9 and 5 more at second 10.1. That is 10 requests in 0.2 seconds without breaking the rule.

### Choosing the key

- **IP address** is available early and cheap, but a whole office or mobile network may share one, and attackers use many.
- **User or API key** is fair, but known only after the token is checked.
- **Use both:** a generous limit per IP first, then a precise one per user.

### Limiting requests in progress

A rate limit counts *arrivals*. It misses the case where 10 requests per second is fine normally but not when each one takes 30 seconds. A **concurrency limit** caps the number in progress at once, which is closer to what really runs out: threads, memory, and database connections. NGINX's `limit_conn` and ASP.NET Core's concurrency limiter do this.

## Example: two stages working together

```haproxy
frontend web
    bind 127.0.0.1:8070
    stick-table type ip size 100k expire 60s store conn_rate(10s),http_req_rate(10s)

    # Before HTTP parsing: refuse new connections from very noisy addresses.
    tcp-request connection track-sc0 src
    tcp-request connection reject if { sc_conn_rate(0) gt 50 }

    # After HTTP parsing: a clear answer for clients that are only a bit too fast.
    http-request deny deny_status 429 if { sc_http_req_rate(0) gt 20 }
    default_backend app
```

A **stick table** is HAProxy's in-memory table of counters, here one row per IP address. Sending 70 requests in quick succession, each on a new connection, gave:

| Requests | Result | Stage reached |
| --- | --- | --- |
| 1 to 20 | `200` | The app |
| 21 to 50 | `429` | Headers read, app never called |
| 51 to 70 | Connection closed | Not even parsed |

Someone slightly too fast gets a helpful message. Someone abusive gets the cheapest possible refusal.

## Common mistakes

- **Doing the expensive check first.** Checking one token's signature is quick, but some tokens need a call to a login server. Put a simple limit per IP address in front, so that a flood of bad tokens doesn't become a flood of calls to that server.
- **Counting per server and forgetting it.** Three proxies that each allow 100 per minute allow up to 300. Divide the limit, or share the counters.
- **Limiting by the proxy's own address.** Behind another proxy, every user appears to have one IP, so one noisy user blocks everyone. See [trusting forwarded headers](08-Running-Them-Safely.md#trusting-forwarded-headers).
- **Logging every blocked request in full.** Under attack, writing the logs can cost more than refusing. Sample them.
- **Blocking health checks.** The load balancer then removes every server.
- **Turning rules on without watching first.** Most tools have a trial mode: detection mode in Azure WAF, `limit_req_dry_run on` in NGINX.

## Sources

- [NGINX `limit_req` module](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html)
- [HAProxy response policies](https://www.haproxy.com/blog/use-haproxy-response-policies-to-stop-threats)
