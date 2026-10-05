# caddy-waf Wiki

A web application firewall that runs inside Caddy itself: regex rules compiled by Go's RE2, IP and DNS blacklists, GeoIP and ASN filtering, Tor exit-node blocking, a per-IP rate limiter and an anomaly score. No sidecar, nothing else in the request path.

The reference documentation is at [caddy-waf.com](https://www.caddy-waf.com), and it is thorough: the request lifecycle, every Caddyfile directive with its default, every JSON field, blocking precedence. This wiki does not repeat it. It covers the things that are only obvious after you have run the module: how to make it apply to your sites at all, why the anomaly threshold behaves differently from how it reads, and what the issue tracker has taught about each version.

Everything on these pages was checked against **v0.4.16** on Caddy **2.11.6**, built with `xcaddy` and exercised with real requests.

## In this wiki

- **[Making it apply](Making-It-Apply)**: `waf` is not an ordered handler, so it needs a `route` block or the `order` global option. This is the single most common reason nothing happens, and the answer for many sites is not the answer for one.
- **[How blocking is actually decided](How-Blocking-Is-Decided)**: `anomaly_threshold` does not gate a rule whose action is `block`, and sixteen of the eighteen shipped rules are exactly that. Raising the threshold is usually not the fix people expect it to be.
- **[The shipped rule sets](Rule-Sets)**: what is in `rules.json`, how `rules-browser-friendly.json` differs (two targets, nothing else), and the state of the `rules/` menu.
- **[Field notes](Field-Notes)**: reports from the tracker, the cause each turned out to have, and the version boundary. Read this before debugging anything on an older build.
- **[FAQ](FAQ)**: scope, reverse-proxy-only setups, Docker, false positives, where to ask.

## Reference

- **[caddy-waf.com](https://www.caddy-waf.com)**: [introduction](https://www.caddy-waf.com/introduction) · [installation](https://www.caddy-waf.com/installation) · [configuration](https://www.caddy-waf.com/configuration) · [rules](https://www.caddy-waf.com/rules) · [blacklists](https://www.caddy-waf.com/blacklists) · [rate limiting](https://www.caddy-waf.com/ratelimit) · [geo blocking](https://www.caddy-waf.com/geoblocking) · [client IP](https://www.caddy-waf.com/client-ip) · [metrics](https://www.caddy-waf.com/metrics) · [dashboard](https://www.caddy-waf.com/dashboard) · [security](https://www.caddy-waf.com/security)
- [Releases](https://github.com/fabriziosalmi/caddy-waf/releases) · [Issues](https://github.com/fabriziosalmi/caddy-waf/issues) · [Changelog](https://github.com/fabriziosalmi/caddy-waf/blob/main/CHANGELOG.md)

## Three things to know before you start

**It has to be reachable.** `waf` is a third-party handler directive with no position in Caddy's standard ordering, so putting it straight into a site block fails to adapt:

```
Error: adapting config using caddyfile: directive 'waf' is not an ordered HTTP handler,
so it cannot be used here - try placing within a route block or using the order global option
```

Both remedies work and they suit different layouts. See [Making it apply](Making-It-Apply).

**A `block` rule blocks on its own.** The threshold is a second, independent path to a 403, not a gate in front of the first. With the shipped rule set the score rarely decides anything. See [How blocking is actually decided](How-Blocking-Is-Decided).

**Check your version before debugging.** Releases up to and including **v0.0.8** re-read the configuration from an empty dispenser during provisioning, which silently reset the anomaly threshold, the logging settings and the GeoIP switches back to defaults. A configuration that looks correct did not take effect. See [Field notes](Field-Notes).
