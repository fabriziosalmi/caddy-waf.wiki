# Field notes

Reports from the [issue tracker](https://github.com/fabriziosalmi/caddy-waf/issues?q=is%3Aissue+is%3Aclosed), what each turned out to be, and the release that fixed it. All are fixed.

**Check your version before debugging.** Several entries below are silent failures where a correct-looking configuration did nothing, and two of them made the module log success while enforcing nothing. Upgrading is cheaper than investigating.

## The IP blacklist never blocked anything

**Affected v0.0.7 through v0.3.6. Fixed in v0.3.7.** [#130](https://github.com/fabriziosalmi/caddy-waf/pull/130)

`loadIPBlacklist` took the trie **by value**, and both callers dereferenced their pointer to satisfy the signature:

```go
m.ipBlacklist = iptrie.NewTrie()
err = m.loadIPBlacklist(m.IPBlacklistFile, *m.ipBlacklist)   // a copy
```

Every insertion landed in that copy and was discarded on return. The trie the middleware consulted stayed empty, while the loader logged `IP blacklist loaded {"valid_entries": N}` on every start.

Any deployment relying on `ip_blacklist_file` had no IP filtering at all, including the large blacklist bundled with the project, and the logs said the opposite. Fifteen releases carried it. The same pull request fixed a deadlock in the blacklist hot reload.

If you are on an affected version, an entry count in the log is not evidence. Test it: put your own address in the file and make a request.

## Every setting reverted to its default

**Affected v0.0.8 and earlier. Fixed in v0.0.9.** [#74](https://github.com/fabriziosalmi/caddy-waf/issues/74), [#52](https://github.com/fabriziosalmi/caddy-waf/issues/52), fixed by [#75](https://github.com/fabriziosalmi/caddy-waf/pull/75)

`Provision` re-ran the Caddyfile loader against an **empty dispenser**:

```go
dispenser := caddyfile.NewDispenser([]caddyfile.Token{})
err = m.configLoader.UnmarshalCaddyfile(dispenser, m)
```

The loader begins by assigning defaults and only then parses tokens. With no tokens to parse, the defaults were all that survived. Everything set in the Caddyfile after the rule files was overwritten at startup:

| Directive | Forced back to |
|---|---|
| `anomaly_threshold` | 5 |
| `log_severity` | `info` |
| `log_json` | off |
| `log_path` | `debug.json` |
| `redact_sensitive_data` | off |
| `log_buffer` | 1000 |
| `block_countries` / `whitelist_countries` | disabled |
| `block_asns` | disabled |

(Current defaults differ from a couple of these: `redact_sensitive_data` is **on** by default since v0.4.15.)

The reported symptom was "anomaly_threshold stuck on 5", which is how it looks in the log. The more serious consequence is that **geo blocking was silently off**, however it was configured.

## POST bodies arrived empty at the upstream

**Fixed in v0.1.5.** [#76](https://github.com/fabriziosalmi/caddy-waf/issues/76)

Phase 2 rules inspect the request body, so the module reads it. It then set `r.Body = http.NoBody`, so the request forwarded upstream carried the original `Content-Length` with no body behind it. Applications saw truncated or aborted requests, and only for POSTs, and only after installing the WAF.

The body is now restored from the bytes already read. Verified on v0.4.16 through a reverse proxy to a server that reports what it received:

```
POST form (64 bytes)  ->  content-length=64 ricevuti=64
POST JSON (31 bytes)  ->  content-length=31 ricevuti=31
POST with SQLi        ->  403
```

Inspection still happens; the upstream gets the whole body.

## CIDR ranges in the IP blacklist did not match

**Fixed in v0.0.7.** [#60](https://github.com/fabriziosalmi/caddy-waf/issues/60), via [#62](https://github.com/fabriziosalmi/caddy-waf/pull/62)

Blocking an address worked from `curl` but not from a browser, which is the signature of a partly working prefix match. The trie implementation was replaced.

Worth noting how these two entries relate: that replacement, `switch to go-trie` in v0.0.7, is also where the by-value defect above was introduced. So a blacklist that behaved oddly before v0.0.7 did nothing at all from v0.0.7 to v0.3.6. Only v0.3.7 and later can be trusted here.

## The default rules blocked ordinary traffic

**Fixed in v0.4.12.** [#185](https://github.com/fabriziosalmi/caddy-waf/issues/185)

Two rules in the shipped set matched normal requests:

- `idor-attacks` matched any common parameter name with a value (`?id=12345`, `?user=alice`, `?download=invoice.pdf`) and any path with a numeric segment. It carried `action: log` but scored 7, above the default threshold of 5, so it blocked anyway.
- `rce-commands-expanded` matched bare command words anywhere, so `?cat=animals`, `?ls=grid`, and User-Agents like `curl/7.88.1` or `python-requests/2.31` were 403s.

Both were rewritten. `rce-commands-expanded` now requires an injection context (a shell metacharacter, a sensitive path, a fetched URL), and `idor-attacks` matches only UUIDs and hex digests in paths, scored 2 with `action: log`.

Verified on v0.4.16 with the default threshold:

```
GET /?id=12345      ->  200
GET /?user=alice    ->  200
GET / (curl UA)     ->  200
GET /?q=1' OR '1'='1  ->  403
UA sqlmap/1.7       ->  403
```

If you are below v0.4.12 and had to disable the WAF because it blocked your own application, this is probably why.

## SSRF rules blocking benign query strings

**Fixed in v0.4.4.** [#160](https://github.com/fabriziosalmi/caddy-waf/issues/160)

`ssrf-internal-ip` and `ssrf-reserved-ip` matched bare prefixes such as `10\.` and `0\.`, so any digit-dot substring tripped them. A Socket.IO cache-buster like `t=N8x0.10`, or a version string `v=2.10.3`, accumulated score until the request was blocked. They now match full dotted quads with word boundaries.

A good example of a general lesson: a pattern that is too loose does not fail loudly, it fails on your users' traffic.

## Panic in `ServeHTTP` with externally generated rules

**Fixed in v0.4.1.** [#144](https://github.com/fabriziosalmi/caddy-waf/issues/144)

A nil pointer dereference in the value extractor, reported while loading OWASP rules produced by an external generator. Rules from outside the repository are worth loading in a staging instance first: they are arbitrary input to the rule loader, and a pattern the generator emits may not be one this engine accepts.

## Opt-in bundles that could not run

**Audited and fixed through v0.4.16.** [#172](https://github.com/fabriziosalmi/caddy-waf/issues/172), [#161](https://github.com/fabriziosalmi/caddy-waf/issues/161), [#200](https://github.com/fabriziosalmi/caddy-waf/pull/200)

Several files under `rules/` did not parse as JSON, and others used RE2-incompatible constructs (a backreference, a lookbehind, a repeat count above 1000) so the rule was inert. Bundles that could not be expressed in RE2 at all were retired rather than left broken. Details and the current verified state are in [The shipped rule sets](Rule-Sets).

## Things that were missing and now exist

Configuration gaps that generated repeat questions, with the release that closed them:

| Need | Directive | Since |
|---|---|---|
| Exempt your LAN from a country whitelist ([#137](https://github.com/fabriziosalmi/caddy-waf/issues/137)) | `whitelist_ip`, including the literal `private_ranges` | v0.3.11 |
| Keep whitelisted addresses in a file, hot-reloaded ([#151](https://github.com/fabriziosalmi/caddy-waf/issues/151)) | `whitelist_file` | v0.4.3 |
| Correct client IP behind a proxy or CDN ([#94](https://github.com/fabriziosalmi/caddy-waf/issues/94)) | `trusted_proxies`, `client_ip_header` | v0.4.5 |

Before `trusted_proxies` existed, every IP-based decision behind Cloudflare or another reverse proxy was made about the proxy's address. If you deployed in that shape on an older version, revisit it: rate limiting, blacklists and geo filtering were all seeing the wrong client.
