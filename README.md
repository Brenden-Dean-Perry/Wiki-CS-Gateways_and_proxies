# Gateways, Proxies, and Load Balancers

A guide to the components that sit between clients and servers: what each one does, how they differ, how to choose, and how they turn away unwanted traffic before it wastes your resources.

You don't need a networking background. This page starts from zero, and the later pages go deep.

## What are these things?

Think of a large office building. Visitors don't wander the halls looking for the right person. They go to a front desk, which checks who they are, sends them to the right floor, and turns some people away.

Network traffic has the same need. Something in the middle receives each request first and decides what to do with it. That something is an **intermediary**, and proxies, load balancers, and gateways are all kinds of intermediary.

### Five words to know first

| Word | Meaning |
| --- | --- |
| **Client** | The program that asks: a browser, a phone app, or another service |
| **Server** | The program that answers, or the machine it runs on |
| **Request** | One question, such as "show me order 42". On the web it is sent using **HTTP**, and has a path (`/orders/42`) and **headers**, which are labeled details such as the host name |
| **IP address and port** | Where to find a program on a network. The address finds the machine, and the port finds the program on it, as in `10.0.1.11:5000` |
| **DNS** | The system that turns a name like `shop.example.com` into an IP address |

Every other term is explained where it first matters, and the [glossary](docs/09-Glossary.md) has them all in one place.

## What problem do they solve?

**Before:** clients connect straight to the application servers.

```mermaid
flowchart LR
    C1[Client] --> A[Server A<br/>encryption, login checks, app]
    C2[Client] --> B[Server B<br/>encryption, login checks, app]
```

Every server is exposed to the internet, and each repeats the same work. If Server A fails, its clients see errors. If you add or move a server, clients have to be told.

**After:** clients connect to one address.

```mermaid
flowchart LR
    C1[Client] --> P[Intermediary<br/>encryption, login checks, routing]
    C2[Client] --> P
    P --> A[Server A<br/>app]
    P --> B[Server B<br/>app]
```

Shared work is done once and servers stay private. You can add, remove, or replace them without clients noticing. The price is one more stop on the journey and one more thing to run. It also needs a backup, because if it fails, everything behind it is unreachable.

## Meet them one at a time: a shop that grows

The easiest way to tell these components apart is to see when each becomes useful. Imagine an online shop.

| The shop's problem | What it adds | What that does |
| --- | --- | --- |
| One server handles everything, including encryption and slow visitors | **Reverse proxy** | Stands in front of the server, and answers the public on its behalf |
| One server is no longer enough, and when it fails the shop is closed | **Load balancer** | Shares requests among several servers, and skips broken ones |
| Partner companies want to use the shop's ordering system, each with its own limits | **API gateway** | Checks *who* is calling, what they may do, and how much they have used |
| Staff computers should reach only approved sites | **Forward proxy** | Stands in front of the *staff*, and controls traffic going out |

An **API** (application programming interface) is a set of requests that programs, not people, use to talk to a system.

```mermaid
flowchart LR
    subgraph out["Traffic going OUT"]
        direction LR
        U[Staff laptop] --> FP[Forward proxy] --> W[Other websites]
    end
```

```mermaid
flowchart LR
    subgraph in["Traffic coming IN"]
        direction LR
        C[Customer] --> RP[Reverse proxy, load balancer,<br/>or API gateway]
        RP --> S1[Server A]
        RP --> S2[Server B]
    end
```

### These are jobs, not products

This is the point that confuses people most. **One product often does several of these jobs at once.** NGINX, a popular free program, can be a reverse proxy, a load balancer, and a simple gateway, all in one configuration file. Azure Application Gateway has "gateway" in its name, but its main jobs are reverse proxy and load balancer.

So ask "what job is it doing here?" instead of "which one is it?"

## Why were they created?

Forward proxies became common in the 1990s, when many machines on a private network needed to share and control one slow connection to the web. As websites outgrew single servers, load balancers spread visitors across several, and reverse proxies took over shared work such as encryption. When companies split applications into many small services and opened them to outside developers, API gateways added per-caller rules.

## A first small example

This is a complete NGINX configuration. It is a reverse proxy and a load balancer in a few lines:

```nginx
events {}

http {
    upstream shop_servers {
        server 10.0.1.11:5000;
        server 10.0.1.12:5000;
    }

    server {
        listen 80;
        server_name shop.example.com;
        location / {
            proxy_pass http://shop_servers;
        }
    }
}
```

| Line | Meaning |
| --- | --- |
| `events {}` | Required by NGINX. Empty means "use the defaults" |
| `upstream shop_servers` | A named group of app servers. NGINX takes turns between them, so this is the **load balancer** |
| `listen` and `server_name` | Answer on port 80 for this host name |
| `location /` | Applies to every path |
| `proxy_pass` | Forward the request to the group, so this is the **reverse proxy** |

A visitor asks for `shop.example.com/orders/42`. NGINX receives the request, picks `10.0.1.11`, asks it the same question, and passes the answer back. The visitor never learns that `10.0.1.11` exists.

## Where to go next

Pick a path. You don't need to read everything.

- **New to this:** read pages 1, 2, and 3 in order, then 5.
- **Have a decision to make:** go to page 5, then 6 if you use Azure.
- **Worried about abuse or overload:** read page 7. Page 4 shows the same ideas in a real configuration.

| Page | What it covers | Level |
| --- | --- | --- |
| [1. Forward and Reverse Proxies](docs/01-Forward-and-Reverse-Proxies.md) | How each works, uses, pros and cons | Beginner |
| [2. Load Balancers](docs/02-Load-Balancers.md) | How work is shared, and how broken servers are found | Beginner to intermediate |
| [3. Gateways](docs/03-Gateways.md) | API gateways, and the other things called "gateway" | Beginner to intermediate |
| [4. NGINX in Practice](docs/04-NGINX.md) | One configuration, built up in five steps | Intermediate, hands-on |
| [5. Compare and Choose](docs/05-Compare-and-Choose.md) | Side-by-side table, decision guide, alternatives | Beginner to intermediate |
| [6. Azure Gateways vs an Internal Reverse Proxy](docs/06-Azure-vs-Internal-Reverse-Proxy.md) | Managed Azure services against one you run yourself | Intermediate |
| [7. Dropping and Blocking Requests](docs/07-Dropping-and-Blocking-Requests.md) | How requests are refused early to save resources | Intermediate |
| [8. Running Them Safely](docs/08-Running-Them-Safely.md) | Common mistakes, error codes, checklist. Optional until you go live | Intermediate to advanced |
| [9. Glossary](docs/09-Glossary.md) | Every term in one line | Reference |
