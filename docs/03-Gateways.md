[← Gateways, Proxies, and Load Balancers](../README.md) | [Previous: Load Balancers](02-Load-Balancers.md) | [Next: NGINX in Practice →](04-NGINX.md)

# Gateways

> **In short:** an API gateway is a reverse proxy that also knows *who is calling* and *what they are allowed to do*. Many unrelated things are also called "gateway", so check which one is meant.

A **gateway** is an entry point from one network or system into another. The term is broad, so the useful question is always "gateway to what?" In application design it nearly always means an **API gateway**.

## API gateway

An **API gateway** is a reverse proxy that understands *APIs and their callers*. A plain reverse proxy asks "where does `/orders` go?" An API gateway also asks "**who** is calling, what are they allowed to do, and how much have they used?"

```mermaid
flowchart LR
    M[Mobile app] --> G
    W[Web app] --> G
    P[Partner company] --> G
    subgraph G["API gateway"]
        direction TB
        A1[Step 1: Check key or token] --> A2[Step 2: Check this caller's limits]
        A2 --> A3[Step 3: Transform and route]
        A3 --> A4[Step 4: Record usage]
    end
    G --> O[Orders service]
    G --> I[Inventory service]
    G --> Y[Payments service]
```

A cheap limit per IP address often runs *before* step 1 to stop obvious floods. Limits per caller have to come after it, because the gateway doesn't know the caller until then.

| Feature | Example |
| --- | --- |
| **Authentication** (who are you?) | Check a token's signature, issuer, and expiry |
| **Coarse authorization** (are you allowed in?) | The token must include the `orders.read` scope |
| **Rate limit** (short term) | 100 calls per minute, to protect the servers |
| **Quota** (long term) | 1 million calls per month, to match a paid plan |
| **Transformation** | Rename a header, or turn an old request format into the new one |
| **Versioning** | `/v1` and `/v2` go to different services |
| **Aggregation** | One mobile call fetches from three services |
| **Developer portal** | Partners sign up, read docs, and get keys |

A **JWT** (JSON Web Token) is the usual kind of token. It is a small signed document stating who the caller is. The gateway can check the signature using a public key it already holds, so a forged or expired token is refused without calling any other service. The weak spot is a token that was stolen or cancelled: its signature is still valid until it expires, so tokens should be short-lived.

**The gateway doesn't replace security in your services.** It can confirm that a caller is logged in, but only the orders service knows whether order 42 belongs to them. Services should also verify the token themselves, or accept connections only from the gateway, because something will eventually reach them by another path.

### Pros and cons

| Pros | Cons |
| --- | --- |
| Consistent rules for every API | Another hop, and more work per request |
| Clients see one API, not many services | Can become a bottleneck, both technical and for teams waiting on changes |
| Per-customer limits, keys, and usage reports | Easy to fill with business logic that belongs in services |
| Protects old backends without changing them | Cost and complexity are excessive for one small app |

**Examples:** Azure API Management, Kong, Apigee, AWS API Gateway, Tyk, or a custom gateway built on YARP or Envoy.

### Backend for frontend

A **backend for frontend (BFF)** is a small gateway per type of client, such as one for mobile and one for web. Each returns exactly what its client needs. Use it when one shared gateway keeps collecting special cases.

## Other things called "gateway"

| Name | What it really is |
| --- | --- |
| **Default gateway** | The router a device uses to reach other networks. It moves packets by IP address (layer 3) and knows nothing of HTTP |
| **NAT gateway** | NAT means network address translation. It lets private machines go *out* through a shared public address |
| **VPN gateway** | The end of an encrypted tunnel between networks |
| **Azure Application Gateway** | A regional L7 load balancer and reverse proxy, with an optional **web application firewall (WAF)**, which looks for attack patterns in requests. Not an API gateway |
| **Azure Gateway Load Balancer** | An L4 balancer that passes traffic through third-party firewall appliances |
| **Kubernetes Gateway API** | A standard way to *describe* routing into a cluster. A controller such as Envoy Gateway or Traefik does the work |
| **Ingress controller** | The older Kubernetes equivalent: a reverse proxy configured by `Ingress` objects |

**If you use Kubernetes:** the community **ingress-nginx** controller was retired in March 2026 and no longer gets security fixes. The Kubernetes project recommends moving to Gateway API or another ingress controller. This concerns that one controller, not the NGINX web server on the next page.

## Reverse proxy, load balancer, or API gateway?

The same request, `GET /orders/42` from a partner, seen by each:

| Component | What it thinks about |
| --- | --- |
| Reverse proxy | "`/orders` goes to the orders service." |
| Load balancer | "Orders server 2 is the least busy. Send it there." |
| API gateway | "This is Contoso, their key is valid, they have used 812 of 1,000 calls. Allow it, and count it." |

## Gateway vs service mesh

Traffic entering your system is called **north-south**. Traffic between your own services is **east-west**. A gateway handles north-south. A **service mesh** (Istio, Linkerd) handles east-west by placing small proxies next to services or on each node, adding encryption, retries, and metrics to internal calls. They work together. A mesh isn't a cheaper gateway, and it is a lot to run for a handful of services.
