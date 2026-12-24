[← Gateways, Proxies, and Load Balancers](../README.md) | [Previous: Gateways](03-Gateways.md) | [Next: Compare and Choose →](05-Compare-and-Choose.md)

# NGINX in Practice

> **In short:** NGINX can be a reverse proxy, a load balancer, and a simple gateway at once. This page builds one configuration in five small steps, then shows what it does under pressure.

**NGINX** (say "engine-x") is a free web server that is also widely used as a reverse proxy, load balancer, and cache.

## Why it handles many connections

A traditional server gives each connection its own **thread**, a separate line of work that uses memory even while it waits. Ten thousand slow visitors then need ten thousand threads, most of them doing nothing.

NGINX uses an **event loop** instead. A few **worker processes**, usually one per CPU core, each watch thousands of connections and act only when one has something to do. It is like one waiter serving many tables: they don't stand at your table while you read the menu.

```mermaid
flowchart LR
    C[Thousands of<br/>connections] --> W1[Worker 1]
    C --> W2[Worker 2]
    W1 --> U[App servers]
    W2 --> U
```

This is why NGINX is a good shield. A slow visitor costs it a little memory, where the same visitor could occupy a whole thread in the app behind it.

## Reading an NGINX file

A **directive** is one instruction ending in a semicolon, such as `listen 8080;`. A **block** groups directives in braces, and blocks nest:

```text
http                     everything about web traffic
├── upstream  { ... }    a named group of app servers
└── server    { ... }    one website
    └── location { ... } rules for some paths of that website
```

A setting placed in an outer block usually applies to the blocks inside it.

## Build it in five steps

The snippets in steps 2 to 5 are parts of the file. The [complete file](#the-complete-file) is further down.

### Step 1: forward requests to one app

```nginx
events {}

http {
    server {
        listen 8080;
        server_name shop.example.com;

        location /orders/ {
            proxy_pass http://127.0.0.1:5001;
        }
    }
}
```

This is already a reverse proxy. The test app behind it prints what it received:

```text
app-a path=/orders/42 host=127.0.0.1:5001 client=
```

It works, but the app doesn't know which site the visitor asked for (`host` is wrong) or who they are (`client` is empty). Step 3 fixes that.

### Step 2: share the work between two apps

```nginx
upstream orders_servers {
    least_conn;
    server 127.0.0.1:5001 max_fails=3 fail_timeout=10s;
    server 127.0.0.1:5002 max_fails=3 fail_timeout=10s;
    keepalive 32;
}
```

`proxy_pass` now points at `http://orders_servers`, and NGINX is a load balancer.

- `least_conn` picks the server with the fewest active connections. Without it, NGINX uses round robin.
- `max_fails=3 fail_timeout=10s` is a passive health check. Three failures within 10 seconds take a server out for 10 seconds.
- `keepalive 32` lets each worker keep up to 32 idle connections open to the apps, which saves opening a new one each time.

### Step 3: tell the app about the visitor

```nginx
proxy_set_header Host              $host;
proxy_set_header X-Forwarded-For   $remote_addr;
proxy_set_header X-Forwarded-Proto $scheme;
```

Words starting with `$` are variables that NGINX fills in. `$remote_addr` is the address that connected to NGINX. Using it *replaces* anything the client sent in `X-Forwarded-For`, so a visitor can't pretend to be someone else.

This is right when NGINX is the first thing the visitor reaches. If another proxy such as Azure Front Door is in front, `$remote_addr` is *that proxy's* address. See [trusting forwarded headers](08-Running-Them-Safely.md#trusting-forwarded-headers).

### Step 4: limit how much one visitor can ask for

```nginx
# In the http block: count requests and connections for each client IP.
limit_req_zone  $binary_remote_addr zone=per_ip_rate:10m rate=5r/s;
limit_conn_zone $binary_remote_addr zone=per_ip_conn:10m;
limit_req_status  429;
limit_conn_status 429;

# In the location block: apply the limits.
limit_req  zone=per_ip_rate burst=10 nodelay;
limit_conn per_ip_conn 20;
```

- `limit_req` limits how *often* one address may ask: 5 per second, with some room for bursts.
- `limit_conn` limits how many requests it may have *in progress* at once: 20.
- A **zone** is the shared memory that holds the counts. Its 10 MB has room for about 80,000 addresses on a 64-bit system.
- By default NGINX refuses with `503`, which suggests the server is broken. `429` means "too many requests", which is clearer.

### Step 5: refuse obvious junk

```nginx
# Give up on slow or oversized requests.
client_header_timeout 10s;
client_max_body_size  2m;

# A separate server block for host names we don't serve.
server {
    listen 8080 default_server;
    return 444;
}
```

`default_server` catches requests whose host name matches no other `server` block. That is typical of scanners that try IP addresses at random. `444` is an NGINX-only code meaning "close the connection and send nothing."

## The complete file

<details>
<summary><strong>nginx.conf</strong> (tested)</summary>

```nginx
events {}

http {
    # --- Counters used by the limits below, one record per client IP ---
    limit_req_zone  $binary_remote_addr zone=per_ip_rate:10m rate=5r/s;
    limit_conn_zone $binary_remote_addr zone=per_ip_conn:10m;
    limit_req_status  429;
    limit_conn_status 429;

    # --- The app servers ---
    upstream orders_servers {
        least_conn;
        server 127.0.0.1:5001 max_fails=3 fail_timeout=10s;
        server 127.0.0.1:5002 max_fails=3 fail_timeout=10s;
        keepalive 32;
    }

    # --- Unknown host names: hang up without replying ---
    server {
        listen 8080 default_server;
        return 444;
    }

    # --- The shop ---
    server {
        listen 8080;
        server_name shop.example.com;

        # Refuse slow or oversized requests.
        client_header_timeout 10s;
        client_body_timeout   10s;
        client_max_body_size  2m;

        # Tell the app about the original request.
        proxy_set_header Host              $host;
        proxy_set_header X-Forwarded-For   $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Reuse connections to the app (automatic from NGINX 1.30).
        proxy_http_version 1.1;
        proxy_set_header Connection "";

        # Don't wait forever for the app.
        proxy_connect_timeout 2s;
        proxy_read_timeout    15s;

        location /orders/ {
            limit_req  zone=per_ip_rate burst=10 nodelay;
            limit_conn per_ip_conn 20;
            proxy_pass http://orders_servers;
        }

        location /admin/ {
            allow 10.0.0.0/8;
            deny  all;
            proxy_pass http://orders_servers;
        }

        location / {
            return 404;
        }
    }
}
```

</details>

In production, the app servers would have private addresses, and `listen` would be `443 ssl` with a certificate.

## Try it yourself

You need NGINX and the .NET 10 SDK. Save this small test app as `Backend.cs`:

<details>
<summary><strong>Backend.cs</strong></summary>

```csharp
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
var name = app.Configuration["name"];

app.MapGet("/{**path}", (HttpRequest r) =>
    $"{name} path={r.Path} host={r.Host} client={r.Headers["X-Forwarded-For"]}\n");

app.Run();
```

</details>

Start two copies and NGINX, each in its own terminal:

```bash
dotnet run Backend.cs -- --name=app-a --urls=http://127.0.0.1:5001
dotnet run Backend.cs -- --name=app-b --urls=http://127.0.0.1:5002
nginx -c "$PWD/nginx.conf" -g "daemon off;"
```

Then act as a visitor who tries to fake their address:

```bash
curl -H 'Host: shop.example.com' -H 'X-Forwarded-For: 6.6.6.6' http://127.0.0.1:8080/orders/42
# app-a path=/orders/42 host=shop.example.com client=127.0.0.1
# Run it again:
# app-b path=/orders/42 host=shop.example.com client=127.0.0.1
```

The two apps share the work, the host is now correct, and the fake `6.6.6.6` is gone.

## What it refuses

| Request | Result | Rule |
| --- | --- | --- |
| Unknown host name | Connection closed, no reply | `return 444` |
| `/admin/` from outside `10.0.0.0/8` (a private address range) | `403` | `deny all` |
| 3 MB upload | `413` | `client_max_body_size 2m` |
| 40 requests at once to `/orders/` | 11 got `200`, 29 got `429` | `limit_req` |

In the last test the two apps together received **11 requests, not 40**. The other 29 never used an app thread or a database connection.

### Why exactly 11?

NGINX uses the **leaky bucket** method. Picture a bucket for each visitor. Each request adds a drop, and the bucket drains at the allowed rate. When it is full, new drops are refused.

| Step | What happens |
| --- | --- |
| Request 1 | Within the rate, so it passes |
| Requests 2 to 11 | Too fast, but `burst=10` gives the bucket room for 10 extra. `nodelay` sends them on at once |
| Requests 12 to 40 | The bucket is full, so they get `429` |
| About a second later | Around 5 places have drained (`rate=5r/s`), so around 5 more can pass |

**Why allow a burst?** One web page may load several things at the same instant. Without `burst`, the second would already be refused.

**What does `nodelay` change?** Without it, the 10 extra requests are still accepted, but released one every 0.2 seconds. That is smoother for the app and slower for the visitor.

## Two useful additions

**Refuse unknown names during the encryption handshake**, before any HTTP is read:

```nginx
server {
    listen 443 ssl default_server;
    ssl_reject_handshake on;
}
```

**Cache answers**, so repeat requests never reach the app:

```nginx
# In the http block:
proxy_cache_path /var/cache/nginx keys_zone=catalog:10m max_size=1g;

# In the server block:
location /catalog/ {
    proxy_pass http://orders_servers;
    proxy_cache catalog;
    proxy_cache_valid 200 60s;
    add_header X-Cache-Status $upstream_cache_status;
}
# First request:  X-Cache-Status: MISS
# Second request: X-Cache-Status: HIT
```

Cache only responses that are the same for everyone. Caching a personal page can show one user's data to another.

## Everyday commands

```bash
nginx -t          # Check the configuration for mistakes
nginx -s reload   # Apply it without dropping active requests
```

Always run the first before the second.

## Pros, cons, and alternatives

| Pros | Cons |
| --- | --- |
| Fast, small, and proven | Some rules surprise people, such as how `location` blocks are matched |
| One tool for many jobs | Active health checks need the paid version, NGINX Plus |
| Huge amount of documentation | No built-in quotas, customer key management, or developer portal |
| Reloads without downtime | You handle updates, certificates, and backup instances |

| Alternative | Choose it when |
| --- | --- |
| **HAProxy** | Load balancing is the main job. Active health checks and detailed statistics are in the free version |
| **Caddy** | You want automatic HTTPS certificates and very little configuration |
| **Traefik** | Servers come and go in containers and should be discovered automatically |
| **Envoy** | You need to change configuration through an API, or you run a service mesh |
| **YARP** | Your team writes .NET and wants routing logic in C# |

## Sources

- [NGINX `limit_req` module](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html)
- [NGINX health checks](https://docs.nginx.com/nginx/admin-guide/load-balancer/http-health-check/)
