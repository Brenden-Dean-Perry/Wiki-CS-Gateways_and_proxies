[← Gateways, Proxies, and Load Balancers](../README.md) | [Previous: Compare and Choose](05-Compare-and-Choose.md) | [Next: Dropping and Blocking Requests →](07-Dropping-and-Blocking-Requests.md)

# Azure Gateways vs an Internal Reverse Proxy

> **In short:** with an Azure gateway, Microsoft runs the machine, and Front Door can stop junk far away from you. With an internal reverse proxy, you run the machine and get full control, but the traffic has already reached your network by the time you refuse it. Many systems use both.

## What is being compared

- **Azure gateways:** managed services such as Front Door, Application Gateway, and API Management. Microsoft runs the machines, and you supply the rules.
- **An internal reverse proxy:** software such as NGINX, HAProxy, IIS, or YARP that *you* run inside your own network, on your own servers, virtual machines, or containers.

These aren't strict opposites. An Azure gateway can have a private address, and an internal proxy can run on a virtual machine in Azure. The real questions are **where is unwanted traffic stopped, and who looks after the machine that stops it?**

## The Azure services

These three are the ones people usually mean by "Azure gateway":

| Service | In plain words | Reach |
| --- | --- | --- |
| **Front Door** | A reverse proxy and cache at Microsoft locations around the world | Global |
| **Application Gateway** | A reverse proxy and load balancer inside your Azure network | One region |
| **API Management (APIM)** | An API gateway: keys, tokens, quotas, developer portal | One region, or several on some tiers |

Front Door and Application Gateway can both include a **web application firewall (WAF)**, which looks for attack patterns in requests. On Front Door, the Standard tier allows only rules you write yourself. Microsoft's ready-made rule sets need the Premium tier.

These four are related and often confused with them:

| Service | In plain words |
| --- | --- |
| **Load Balancer** | An L4 load balancer for any TCP or UDP traffic. It passes packets through without reading them |
| **Traffic Manager** | Answers DNS questions with the best region. It never touches the traffic itself |
| **Azure Firewall** | A network firewall, used mostly for outbound and non-web traffic |
| **Network security group (NSG)** | A list of allow and deny rules, by address and port, for part of your network. Not a proxy |

A **virtual network (VNet)** is your private network in Azure. APIM can share work among several backends, but Microsoft advises against adopting it for that reason alone.

## The same request, two paths

```mermaid
flowchart LR
    C[Client]
    subgraph AZ["Azure gateways"]
        direction LR
        FD[Front Door edge<br/>near the client] --> AGW[Application Gateway<br/>your region] --> APIM[API Management]
    end
    subgraph INT["Internal reverse proxy"]
        direction LR
        PIPE[Your internet link<br/>and firewall] --> NG[NGINX or YARP<br/>your server]
    end
    C --> FD
    C --> PIPE
    APIM --> APP1[App]
    NG --> APP2[App]
```

The Azure side shows the longest version. Most systems need only one or two of the three.

Suppose a flood of junk requests arrives, and your rules can recognize it:

| | Front Door in front | Only an internal reverse proxy |
| --- | --- | --- |
| Where it is stopped | At Microsoft's edge, near the sender | On your server |
| Your internet link | Never sees it | Carries all of it |
| Your CPU | Not used for what the edge refuses | Used for TCP, TLS, and rule checks |
| If the flood is bigger than your link | Spread across a very large network | **The site goes down, even if NGINX refuses every request perfectly** |

That last row matters most. A proxy can protect the *app* behind it, but it can't protect the *link in front of it*.

Front Door isn't magic, though. Requests that look normal still pass through to you, so you need limits further in as well.

For traffic that starts and ends inside your own network, the picture flips. Sending it out to a public edge and back adds delay and exposure, so an internal proxy, or an Azure gateway with a private address, is the better fit.

## Comparison

| | Azure gateways | Internal reverse proxy |
| --- | --- | --- |
| **Patching and failover** | Microsoft does it. You still choose availability zones and instance counts | You do it, and you need at least two instances |
| **Scaling** | Automatic, not instant. Application Gateway takes about 3 to 5 minutes to add instances, so set a sensible minimum | You add machines or containers |
| **Cost** | Ongoing fee plus usage | Free software, but servers and staff time |
| **Attack rules (WAF)** | Managed rule sets maintained by Microsoft (Front Door needs Premium) | Add and maintain your own, such as the OWASP Core Rule Set |
| **Flexibility** | Only what the service offers | Anything. YARP lets you write rules in C# |
| **Floods from many machines (DDoS attacks)** | Front Door includes protection. For Application Gateway, add Azure DDoS Protection to its public address | Limited by your own link |
| **Logins and secrets** | Built to work with Microsoft Entra ID (logins) and Key Vault (certificates and secrets) | You connect it yourself |
| **Works outside Azure** | No, apart from APIM's self-hosted gateway on some tiers | Yes, the same everywhere |
| **Seeing what happened** | Azure Monitor logs, once you turn them on | Full access to the machine and its logs |
| **Delay for internal calls** | Extra hop, possibly a different network | Can sit next to the app |

### Choose Azure gateways when

- The app is public and could be attacked.
- The app already runs in Azure and the team is small.
- You need managed attack rules or a partner-facing API program.

### Choose an internal reverse proxy when

- Traffic stays inside your network, or the servers are on-premises.
- You need custom behavior or the same setup in several clouds.
- You already have people who run it well.

## How each one refuses requests

| Where | How it refuses | What the client sees | Does it reach your app? |
| --- | --- | --- | --- |
| **NSG** | Silently discards the packet | A timeout | No |
| **Public Load Balancer** | Closed to inbound traffic until an NSG allows it | A timeout | No |
| **Front Door WAF** | Block, rate limit, or challenge at the edge | `403` by default, configurable | No, nor your VNet |
| **Application Gateway WAF** | Block or rate limit in your region | `403` by default, configurable to others such as `429` | No |
| **APIM `rate-limit`** | Counts calls over a short period | `429` with `Retry-After` | No |
| **APIM `quota`** | Counts calls or bandwidth over a long period | `403` with `Retry-After` | No |
| **APIM `validate-jwt`** | Checks the token | `401` by default | No |
| **NGINX** | `deny`, `limit_req`, `return 444` | `403`, `429`, or a closed connection | No, but it reaches *your server* |

### API Management example

A **policy** is a rule written in XML. Policies in the `inbound` section run before the backend is called. If one refuses, the request ends there:

```xml
<policies>
  <inbound>
    <base />
    <!-- Cheap check first: 100 calls per minute for each IP address. -->
    <rate-limit-by-key calls="100" renewal-period="60"
                       counter-key="@(context.Request.IpAddress)" />
    <!-- Then verify the token. Failure returns 401. -->
    <validate-jwt header-name="Authorization" failed-validation-httpcode="401">
      <openid-config url="https://login.microsoftonline.com/{tenant-id}/v2.0/.well-known/openid-configuration" />
      <audiences>
        <audience>api://orders</audience>
      </audiences>
    </validate-jwt>
  </inbound>
  <backend><base /></backend>
  <outbound><base /></outbound>
  <on-error><base /></on-error>
</policies>
```

`rate-limit-by-key` isn't available on the Consumption tier. The simpler `rate-limit` policy, which counts per subscription key, is.

If another proxy such as Application Gateway sits in front, `IpAddress` may be *that proxy's* address, and every caller would share one limit. Use a trusted forwarded address or a caller ID instead.

### YARP example (internal, in C#)

YARP is Microsoft's reverse proxy library for .NET, and runs inside an ASP.NET Core app. The rate limiter runs **before** the proxy step, so refused requests are never forwarded:

<details>
<summary><strong>Gateway.cs</strong></summary>

```csharp
#:sdk Microsoft.NET.Sdk.Web
#:package Yarp.ReverseProxy@2.3.0

using System.Threading.RateLimiting;
using Yarp.ReverseProxy.Configuration;

var builder = WebApplication.CreateBuilder(args);

// Reject the 6th request (and later ones) from one IP address in each 10-second window.
builder.Services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
    options.AddPolicy("per-client", context =>
        RateLimitPartition.GetFixedWindowLimiter(
            context.Connection.RemoteIpAddress?.ToString() ?? "unknown",
            _ => new FixedWindowRateLimiterOptions
            {
                PermitLimit = 5,
                Window = TimeSpan.FromSeconds(10)
            }));
});

RouteConfig[] routes =
[
    new()
    {
        RouteId = "orders",
        ClusterId = "orders-servers",
        RateLimiterPolicy = "per-client",
        Match = new() { Path = "/orders/{**rest}" }
    }
];

ClusterConfig[] clusters =
[
    new()
    {
        ClusterId = "orders-servers",
        LoadBalancingPolicy = "RoundRobin",
        Destinations = new Dictionary<string, DestinationConfig>
        {
            ["a"] = new() { Address = "http://127.0.0.1:5001" },
            ["b"] = new() { Address = "http://127.0.0.1:5002" }
        }
    }
];

builder.Services.AddReverseProxy().LoadFromMemory(routes, clusters);

var app = builder.Build();
app.UseRateLimiter();
app.MapReverseProxy();
app.Run("http://127.0.0.1:8090");
// With this limit, seven quick requests give: 200 200 200 200 200 429 429
```

</details>

## Details that surprise people

- **A WAF in detection mode blocks nothing.** It only logs. Start there to find false alarms, then switch to **prevention** mode.
- **Blocked isn't always free.** Front Door doesn't send a blocked request to your app, but it still bills for the request and for the response it returns.
- **Rate limits are approximate.** Front Door counts separately at each edge location. APIM counts separately at each gateway, and Microsoft says its limiting is never completely accurate. Use limits for protection, not for exact billing.
- **A WAF adds work.** Application Gateway holds each request until it has fully arrived so that it can inspect it, which can noticeably delay uploads of 30 MB or more.
- **Attackers will look for a way around.** If your app also has a public address, they can skip the gateway. Accept traffic only from the gateway.

To lock an app down to Front Door, allow only the `AzureFrontDoor.Backend` service tag **and** check that the `X-Azure-FDID` header holds your own Front Door ID. The tag alone isn't enough, because it covers every customer's Front Door. Front Door Premium can instead connect privately through Private Link.

## Using both

Many systems do, and it is often the best answer: Azure handles public risk, and an internal proxy handles local routing.

```mermaid
flowchart LR
    C[Client] --> FD[Front Door + WAF<br/>floods, attack patterns]
    FD --> AG[Application Gateway<br/>entry to your VNet]
    AG --> NG[NGINX or YARP<br/>app-specific routing and limits]
    NG --> A[Orders]
    NG --> B[Inventory]
```

Give each layer a distinct job. Don't run a full WAF in two places without a reason, because you will pay twice and tune the same rules twice.

## Sources

- [Load-balancing options in Azure](https://learn.microsoft.com/azure/architecture/guide/technology-choices/load-balancing-overview)
- [Well-Architected guide for Application Gateway](https://learn.microsoft.com/azure/well-architected/service-guides/azure-application-gateway)
- [Rate limiting for Azure Front Door](https://learn.microsoft.com/azure/web-application-firewall/afds/waf-front-door-rate-limit)
- [WAF on Azure Front Door](https://learn.microsoft.com/azure/frontdoor/waf-overview)
- [Azure Front Door billing](https://learn.microsoft.com/azure/frontdoor/billing)
- [APIM `rate-limit` policy](https://learn.microsoft.com/azure/api-management/rate-limit-policy) and [`quota` policy](https://learn.microsoft.com/azure/api-management/quota-policy)
