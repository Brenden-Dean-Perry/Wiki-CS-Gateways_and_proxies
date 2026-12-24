[← Gateways, Proxies, and Load Balancers](../README.md) | [Previous: Forward and Reverse Proxies](01-Forward-and-Reverse-Proxies.md) | [Next: Gateways →](03-Gateways.md)

# Load Balancers

> **In short:** a load balancer shares work among servers that can all do the same job, and stops sending work to the ones that are broken.

The group of servers is called a **pool**, **backend pool**, or **upstream**. Sharing work gives you two things:

- **Scale:** more servers can handle more work.
- **Availability:** when one server fails, the others carry on.

It is like the single queue at a bank with several tellers. The comparison breaks down in one way: a person in the queue can see which teller is free, while a load balancer has to *estimate* it from the outside.

## Two kinds: layer 4 and layer 7

Networking is described in numbered layers. You need only two of them here:

- **Layer 4 (L4), transport,** moves data between programs. The main methods are **TCP**, which opens a connection and makes sure everything arrives in order, and **UDP**, which sends without checking. An L4 load balancer sees IP addresses and ports. It is like sorting mail by the address on the envelope.
- **Layer 7 (L7), application,** is the conversation itself, such as HTTP. An L7 load balancer reads the host name, path, and headers. It is like opening the letter to decide who should handle it.

| | L4 | L7 |
| --- | --- | --- |
| Can route by | IP address and port | Host, path, header, cookie, method |
| Work per request | Very little | More: it reads HTTP and usually decrypts TLS first |
| Protocols | Anything over TCP or UDP | HTTP and what is built on it, such as gRPC and WebSocket |
| Can return an HTTP error such as `429` | No, it can only drop or reset a connection | Yes |

L7 must decrypt HTTPS because the path and headers are inside the encrypted part.

**L4 decides once per connection**, and the traffic can stay encrypted:

```mermaid
flowchart LR
    C1[Client] -->|"one TCP connection"| LB4[L4 balancer]
    LB4 -->|"the whole connection"| S1[Server A]
    LB4 -.->|"not used for this connection"| S0[Server B]
```

**L7 decides for every request**, so one connection can feed several servers:

```mermaid
flowchart LR
    C2[Client] -->|"one HTTPS connection"| LB7[L7 balancer]
    LB7 -->|"GET /orders"| S2[Orders server]
    LB7 -->|"GET /images/x.png"| S3[Image server]
```

An **L7 load balancer is always a reverse proxy**: it ends the client's connection and starts its own. An L4 load balancer may be either of two kinds:

- **Pass-through:** it forwards the packets, and the server completes the TCP connection with the client. Azure Load Balancer works this way.
- **Terminating (TCP proxy):** it accepts the TCP connection and opens another, without reading HTTP. HAProxy's `mode tcp` and NGINX's `stream` module work this way.

**Why per-connection balancing can go wrong:** HTTP/2 and gRPC send many requests over one long-lived connection. An L4 balancer picks a server once, so one busy client can load a single server while the others sit idle. An L7 balancer can spread those same requests.

## How it picks a server

| Algorithm | How it works | Good for | Watch out for |
| --- | --- | --- | --- |
| **Round robin** | Takes turns: A, B, C, A... | Similar servers and similar requests | Ignores how busy a server is |
| **Weighted** | Takes turns, but A gets more | Mixed server sizes, gradual rollouts | Weights go stale |
| **Least connections** | Picks the server with the fewest active connections or requests | Requests of very different lengths | A server that fails *fast* looks idle and attracts traffic |
| **Hash** | Computes a server from a value such as the client IP | Keeping a client on one server, cache reuse | Uneven when many users share one IP |
| **Power of two choices** | Picks two at random, uses the less busy one | Many balancers without shared state | Slightly less even than a full comparison |

Not sure? Start with round robin. Change to least connections if some requests take much longer than others.

### Worked example: why round robin struggles with a slow server

1,000 requests arrive per second. Server A takes 0.1 seconds for each. Server B has a problem and takes 1 second.

To find how many requests are in progress on a server, multiply how many arrive per second by how long each takes. This is **Little's law**. With round robin, each server gets 500 per second:

- Server A: 500 × 0.1 = **50** in progress
- Server B: 500 × 1 = **500** in progress

Least connections evens out the number *in progress* instead of the number *sent*. A simulation of both gave:

| | Sent to A | In progress on A | Sent to B | In progress on B |
| --- | --- | --- | --- | --- |
| Round robin | 499 per s | 50 | 499 per s | **499** |
| Least connections | 904 per s | 90 | 95 per s | **95** |

Round robin keeps piling work on the struggling server. Least connections shifts most of it away, without being told that B is slow.

The effect depends on being busy. At only 10 requests per second, both servers are often idle and tie, so least connections helps less: B still received about 1 in 5 requests.

## Health checks

A load balancer must know which servers are usable.

- **Active check:** it asks on a schedule, such as `GET /healthz` every 5 seconds. It finds a failure even without traffic.
- **Passive check:** it watches real requests, and stops using a server after several fail. It costs nothing extra, but some users hit the failure first.

```mermaid
stateDiagram-v2
    [*] --> Healthy
    Healthy --> Unhealthy: 3 failed checks in a row
    Unhealthy --> Healthy: 2 good checks in a row
    Healthy --> Draining: being removed
    Draining --> [*]: active requests finished
```

The numbers are examples, and every product lets you set them. Requiring several failures in a row stops one lost packet from removing a good server. **Draining** means sending no new work to a server while it finishes what it has, so deployments don't cut users off.

**What should `/healthz` test?** Test whether *this* server can work. If it also tests a shared database, a brief database problem makes every server fail at once, and the load balancer has nowhere to send anyone.

## Sticky sessions

**Session affinity** ("sticky sessions") sends the same client to the same server each time, usually with a **cookie**, a small value the browser stores and sends back. It is needed when a server keeps login or cart data in its own memory. The cost is uneven load, and users lose that data when the server goes away. Storing sessions in a shared place such as Redis, a fast in-memory data store, is usually better.

## Global load balancing

To spread users across regions, the choice has to happen before traffic reaches one region:

- **DNS-based:** the name resolves to a different address depending on location or health. It is simple and works for any protocol, but clients cache DNS answers, so failover is slow. Azure Traffic Manager works this way.
- **Anycast:** many locations announce the same IP address, and the internet's routing takes each user to a nearby one. Azure Front Door works this way, as do many content delivery networks (companies that keep copies of websites near users).

## Pros and cons

| Pros | Cons |
| --- | --- |
| Survives the loss of a server | Is itself a failure point, so it needs a second instance |
| Add capacity by adding servers | Doesn't help if the bottleneck is a shared database |
| Update servers one at a time without downtime | The app should be **stateless** (keep no user data on one server) |
| L4: very fast, any protocol | L4: can't route by path or block by content |
| L7: smart routing, retries per request | L7: more CPU, and it handles your certificates |

**Examples:** HAProxy, NGINX, Envoy, F5 BIG-IP, Linux IPVS, Azure Load Balancer (L4), Azure Application Gateway (L7, with an L4 TCP/TLS option), AWS NLB (L4) and ALB (L7).
