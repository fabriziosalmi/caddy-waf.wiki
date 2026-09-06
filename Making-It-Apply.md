# Making it apply

The most reported problem with this module is not a rule or a threshold. It is that the WAF is not in the request path at all, or is in it for one site and not the others.

## Why a bare `waf` block fails

`waf` is registered with `httpcaddyfile.RegisterHandlerDirective`, but it is a third-party module, so it has no position in Caddy's standard directive ordering. Caddy refuses to guess:

```
Error: adapting config using caddyfile: directive 'waf' is not an ordered HTTP handler,
so it cannot be used here - try placing within a route block or using the order global option
```

The message names both remedies. They are not equivalent in practice.

## Option A: a `route` block

This is what the README and the documentation use. Inside `route`, directives run in the order written, so the WAF runs before whatever it protects:

```caddyfile
:8080 {
    route {
        waf {
            rule_file rules.json
            anomaly_threshold 20
        }
        reverse_proxy localhost:3000
    }
}
```

Clear and local. The drawback appears once you have more than one site: every site block needs its own `route`, and the `waf` block cannot be shared with a snippet unless the snippet carries the `route` too.

## Option B: `order waf first`

Declare the position once in the global options block and `waf` becomes usable like any built-in directive:

```caddyfile
{
    order waf first
}

app.example.com {
    waf {
        rule_file rules.json
        anomaly_threshold 20
    }
    reverse_proxy localhost:3000
}
```

`first` puts it ahead of every other handler, which is what you want for a firewall. This is the form that makes the next section possible.

## Many sites: one snippet, imported

With the ordering declared globally, the WAF configuration becomes a snippet:

```caddyfile
{
    order waf first
}

(waf_standard) {
    waf {
        rule_file          rules.json
        ip_blacklist_file  ip_blacklist.txt
        dns_blacklist_file dns_blacklist.txt
        anomaly_threshold  20
        log_severity       warn
    }
}

app.example.com {
    import waf_standard
    reverse_proxy localhost:3000
}

api.example.com {
    import waf_standard
    reverse_proxy localhost:4000
}
```

A site that needs different tuning imports nothing and writes its own block, or you keep two snippets. There is no inheritance and no override: a `waf` block is complete in itself.

### Each site gets its own instance, and its own counters

This is worth knowing before you rely on the rate limiter. Every site block that imports the snippet is provisioned as a **separate handler instance with separate state**. Verified with `requests 3` in a window, the same client IP, two sites importing the same snippet:

```
site A:  200  200  200  429      <- budget exhausted
site B:  200  200  200           <- untouched, full budget
```

So the limit is per site, not per client. Across ten sites sharing one snippet, a single IP can make ten times the configured number of requests before anything says no. Size the limit accordingly, or rate limit at a layer that sees all of them.

The same applies to anything else the instance holds, including the in-memory blacklist structures: ten sites means ten copies loaded.

## Where the metrics endpoint lands

`metrics_endpoint /waf_metrics` is served by the WAF handler itself, so it exists on every site that loads the module, and it is subject to the rest of the pipeline. In particular **the metrics endpoint is rate limited like any other path**. With `requests 3`, from a counter with nothing else on it:

```
GET /waf_metrics  ->  200
GET /waf_metrics  ->  200
GET /waf_metrics  ->  200
GET /waf_metrics  ->  429
```

A Prometheus scrape every 15 seconds against a limiter configured in requests-per-minute will lock itself out and produce gaps that look like the WAF crashing. Either exempt the scraper's address with `whitelist_ip`, or scope the limiter to the paths you actually want limited with `paths` instead of `match_all_paths true`.

## When Caddy is only a reverse proxy

Nothing changes. The WAF inspects the request as it arrives at Caddy and, in phases 3 and 4, the response coming back from the upstream. The upstream never sees the module and needs no cooperation. What it does see is the client address that Caddy presents, so if the WAF sits behind Cloudflare or another proxy, configure `trusted_proxies` and `client_ip_header` or every decision will be made about the proxy's IP rather than the client's. That is its own topic, on the [client IP page](https://www.caddy-waf.com/client-ip).

## caddy-docker-proxy and label-driven configuration

The ordering problem is the same one, expressed in labels: a bare `waf` label produces the same adaptation error. Declare `order waf first` in the global options of the base Caddyfile that the docker-proxy instance starts from, then the WAF can be attached per container. Discussion and a worked example are in [#16](https://github.com/fabriziosalmi/caddy-waf/issues/16), and [#48](https://github.com/fabriziosalmi/caddy-waf/issues/48) covers the same ground for a multi-subdomain deployment.

## Checking it before you deploy it

```bash
caddy validate --adapter caddyfile --config Caddyfile
```

This adapts *and* provisions, so it catches the ordering error, a missing `rule_file`, and an unreadable rule or blacklist file. It does not tell you whether traffic is inspected. For that, send something that should be blocked:

```bash
curl -s -o /dev/null -w '%{http_code}\n' -A 'sqlmap/1.7' http://localhost:8080/
# 403
```

A configuration that adapts is not a configuration that protects. The scanner User-Agent is the cheapest end-to-end proof that requests are reaching the module.
