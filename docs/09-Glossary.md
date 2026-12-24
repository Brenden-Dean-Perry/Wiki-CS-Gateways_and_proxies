[← Gateways, Proxies, and Load Balancers](../README.md) | [Previous: Running Them Safely](08-Running-Them-Safely.md)

# Glossary

Each term in one line, with the page that explains it.

| Term | Meaning | More |
| --- | --- | --- |
| **API** | A set of requests that programs use to talk to a system | [Gateways](03-Gateways.md) |
| **API gateway** | A reverse proxy that also knows who is calling and applies rules per caller | [Gateways](03-Gateways.md) |
| **Backend, upstream** | The server or group of servers behind a proxy | [Load Balancers](02-Load-Balancers.md) |
| **Cache** | A kept copy of an answer, reused instead of asking again | [Forward and Reverse Proxies](01-Forward-and-Reverse-Proxies.md) |
| **CDN** | Content delivery network: servers around the world that keep copies near users | [Compare and Choose](05-Compare-and-Choose.md) |
| **Circuit breaker** | Stops calling a failing backend for a while so that it can recover | [Dropping and Blocking Requests](07-Dropping-and-Blocking-Requests.md) |
| **Client** | The program that asks | [Start page](../README.md) |
| **DDoS** | Distributed denial of service: a flood from many machines at once | [Dropping and Blocking Requests](07-Dropping-and-Blocking-Requests.md) |
| **DNS** | Turns names into IP addresses | [Start page](../README.md) |
| **Draining** | Letting a server finish its work before it is removed | [Load Balancers](02-Load-Balancers.md) |
| **Forward proxy** | A go-between that works for clients | [Forward and Reverse Proxies](01-Forward-and-Reverse-Proxies.md) |
| **Header** | A labeled detail sent with a request or response | [Start page](../README.md) |
| **Health check** | A test of whether a server can take work | [Load Balancers](02-Load-Balancers.md) |
| **Hop** | One stop on a request's journey | [Forward and Reverse Proxies](01-Forward-and-Reverse-Proxies.md) |
| **Idempotent** | Safe to repeat without changing the result | [Running Them Safely](08-Running-Them-Safely.md) |
| **JWT** | JSON Web Token: a small signed document stating who the caller is | [Gateways](03-Gateways.md) |
| **L4, layer 4** | The level of connections: IP addresses, ports, TCP, and UDP | [Load Balancers](02-Load-Balancers.md) |
| **L7, layer 7** | The level of the conversation itself, such as HTTP | [Load Balancers](02-Load-Balancers.md) |
| **Load balancer** | Shares work among servers that do the same job | [Load Balancers](02-Load-Balancers.md) |
| **Load shedding** | Refusing some work on purpose so that the rest succeeds | [Dropping and Blocking Requests](07-Dropping-and-Blocking-Requests.md) |
| **NSG** | Azure network security group: allow and deny rules by address and port | [Azure Gateways vs an Internal Reverse Proxy](06-Azure-vs-Internal-Reverse-Proxy.md) |
| **Quota** | A long-term limit, such as calls per month | [Gateways](03-Gateways.md) |
| **Rate limit** | A short-term limit, such as calls per second | [Dropping and Blocking Requests](07-Dropping-and-Blocking-Requests.md) |
| **Reverse proxy** | A go-between that works for servers | [Forward and Reverse Proxies](01-Forward-and-Reverse-Proxies.md) |
| **Service mesh** | Small proxies that handle calls between your own services | [Gateways](03-Gateways.md) |
| **Session affinity** | Sending a client to the same server each time. Also called sticky sessions | [Load Balancers](02-Load-Balancers.md) |
| **Stateless** | Keeping no user data on one particular server | [Load Balancers](02-Load-Balancers.md) |
| **TCP, UDP** | The two main ways to move data between programs. TCP checks delivery and UDP doesn't | [Load Balancers](02-Load-Balancers.md) |
| **TLS** | The encryption that turns HTTP into HTTPS | [Forward and Reverse Proxies](01-Forward-and-Reverse-Proxies.md) |
| **TLS termination** | Decrypting HTTPS at the proxy | [Forward and Reverse Proxies](01-Forward-and-Reverse-Proxies.md) |
| **VNet** | Virtual network: your private network in Azure | [Azure Gateways vs an Internal Reverse Proxy](06-Azure-vs-Internal-Reverse-Proxy.md) |
| **WAF** | Web application firewall: looks for attack patterns in requests | [Azure Gateways vs an Internal Reverse Proxy](06-Azure-vs-Internal-Reverse-Proxy.md) |

## HTTP codes used when refusing

| Code | Meaning |
| --- | --- |
| `401` | We don't know who you are. Log in or send a valid token |
| `403` | We won't allow this |
| `413` | Too large |
| `429` | Too many requests. Slow down |
| `503` | Not available right now |

Codes about *failing* rather than refusing, such as `502` and `504`, are on the [Running Them Safely](08-Running-Them-Safely.md#what-the-error-codes-mean) page.
