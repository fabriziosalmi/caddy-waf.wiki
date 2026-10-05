# FAQ

### Nothing is blocked. Where do I start?

Send a request that must be blocked and see what happens:

```bash
curl -s -o /dev/null -w '%{http_code}\n' -A 'sqlmap/1.7' http://localhost:8080/
```

A `403` means the module is in the path and working. A `200` means it is not being reached, and the cause is almost always the directive ordering: see [Making it apply](Making-It-Apply). If `caddy validate` fails with `directive 'waf' is not an ordered HTTP handler`, that is the same problem at adaptation time.

### Everything is blocked. What do I turn down?

Read the log line first and take `rule_id` and `final_block_reason`. If it says `Rule action is 'block'`, raising `anomaly_threshold` will not help, because that path does not consult the score: see [How blocking is actually decided](How-Blocking-Is-Decided). Edit the rule, switch it to `action: log`, or whitelist the source.

If the false positives come from headers or cookies, try `rules-browser-friendly.json`, which is the same rule set with two narrower target lists.

And check your version: releases before v0.4.12 shipped two rules that blocked ordinary parameters and common client User-Agents. See [Field notes](Field-Notes).

### Does it work if Caddy is only my reverse proxy?

Yes, and that is the usual deployment. The WAF inspects requests as they arrive and responses as they come back from the upstream. The upstream needs no changes and never knows the module is there. What it does need is a correct client IP: behind Cloudflare or another proxy, set `trusted_proxies` and `client_ip_header`, otherwise every IP decision is made about the proxy.

### How do I apply it to all my sites?

Declare `order waf first` once in the global options, put the `waf` block in a snippet, and `import` it into each site. Full example, including what it costs you, in [Making it apply](Making-It-Apply). The short version of the cost: each site gets its own handler instance, so rate limit counters are per site rather than per client.

### Does the rate limiter apply to the metrics endpoint?

Yes. `/waf_metrics` goes through the same pipeline as everything else, so a scraper can rate limit itself out and produce gaps that look like the WAF failing. Either whitelist the scraper's address or scope the limiter with `paths` instead of `match_all_paths true`.

### Do I need to load the files under `rules/`?

No. `rules.json` is the shipped set and is complete on its own. The `rules/` directory is a menu of single-topic bundles you can add with additional `rule_file` lines. They are not loaded implicitly, and they are not required.

### Why does my rule never match?

Most often the pattern does not compile. Go's RE2 has no backreferences and no lookaround, and caps repeat counts at 1000, so `(?=…)`, `(?<!…)`, `\1` and `.{5000,}` are all rejected and the rule is dropped at load. Run Caddy with `debug` in the global options and look for the load messages. The trade-off is deliberate: RE2 matches in linear time, so a hostile request cannot cause catastrophic backtracking.

The other common cause is a `targets` list that does not include where the value actually appears. `ARGS` is not `BODY`, and neither is `HEADERS`.

### Two rule files, and one rule seems to be missing

Rule IDs are unique across every file loaded, and a duplicate is discarded with a debug-level message rather than merged. `rules.json` and `rules/ssrf.json` share two IDs, so loading both drops those two from the second file. See [The shipped rule sets](Rule-Sets).

### Can I run it in Docker?

Yes. There is a published image, `ghcr.io/fabriziosalmi/caddy-waf`, and the repository ships a `Dockerfile` and a Compose file. The [Docker page](https://www.caddy-waf.com/docker) covers both. Building your own image with `xcaddy` is the path when you need other Caddy modules in the same binary.

### Does it work with caddy-docker-proxy?

Yes, with the same ordering caveat: declare `order waf first` in the base Caddyfile that the docker-proxy instance starts from, then attach the WAF through labels. See [#16](https://github.com/fabriziosalmi/caddy-waf/issues/16).

### Is it a registered Caddy module?

Yes. It appears in the Caddy module list and can be selected on the [Caddy download page](https://caddyserver.com/download?package=github.com%2Ffabriziosalmi%2Fcaddy-waf), so you can get a binary without a Go toolchain. `caddy add-package` also works, but Caddy's maintainers have proposed moving that command out of core, so it is not a good foundation for a deployment ([#138](https://github.com/fabriziosalmi/caddy-waf/issues/138)).

### How do I see what it is doing?

Three ways, in increasing effort: the `/waf_metrics` JSON endpoint, the structured log (`log_json`, `log_path`), and the opt-in [dashboard](https://www.caddy-waf.com/dashboard). There are worked examples for [Prometheus](https://www.caddy-waf.com/prometheus) and for shipping the JSON log to ELK.

Since v0.4.15 `redact_sensitive_data` is **on by default**, so sensitive query parameters and header values are masked in the log. If you turn it off (`redact_sensitive_data off`), the log carries them as they arrived — consider what that means before pointing it at shared storage.

### Where do I ask something not covered here?

[Discussions](https://github.com/fabriziosalmi/caddy-waf/discussions) for questions about running it, [issues](https://github.com/fabriziosalmi/caddy-waf/issues) for a bug or a false positive. A false positive report is most useful with the request that triggered it, the `rule_id` from the log, and your version. A security vulnerability goes through the process in [SECURITY.md](https://github.com/fabriziosalmi/caddy-waf/blob/main/SECURITY.md), not a public issue.
