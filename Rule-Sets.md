# The shipped rule sets

Three things ship in the repository and they are not layers of the same thing: `rules.json` is the curated set, `rules-browser-friendly.json` is a variant of it, and `rules/` is a menu of single-topic bundles. Nothing loads automatically. Whatever you name in `rule_file` is what runs.

Inventory below is from **v0.4.14**.

## `rules.json`, the set almost everyone runs

Eighteen rules. Sorted by phase, then score:

| Rule | Phase | Score | Action | Targets |
|---|---|---|---|---|
| `block-scanners` | 1 | 10 | block | `HEADERS:User-Agent` |
| `header-attacks-consolidated` | 1 | 9 | block | `HEADERS` |
| `path-traversal` | 1 | 9 | block | `URI`, `HEADERS` |
| `sensitive-files` | 1 | 9 | block | `URI` |
| `crlf-injection-headers` | 1 | 4 | **log** | `HEADERS` |
| `insecure-deserialization-java` | 2 | 9 | block | `BODY`, `HEADERS`, `COOKIES` |
| `path-traversal-body` | 2 | 9 | block | `BODY` |
| `ssrf-attacks` | 2 | 9 | block | `ARGS`, `BODY`, `COOKIES` |
| `xss-attacks` | 2 | 9 | block | `BODY`, `ARGS` |
| `log4shell-jndi` | 2 | 9 | block | `ARGS`, `BODY`, `HEADERS` |
| `nosql-operator-injection` | 2 | 8 | block | `ARGS`, `BODY` |
| `sql-injection` | 2 | 7 | block | `ARGS`, `HEADERS` |
| `sql-injection-body` | 2 | 7 | block | `BODY` |
| `ssrf-internal-ip` | 2 | 7 | block | `URI`, `ARGS` |
| `double-encoded-injection-chars` | 2 | 6 | block | `URI`, `ARGS`, `BODY` |
| `rce-commands-expanded` | 2 | 5 | block | `ARGS` |
| `ssrf-reserved-ip` | 2 | 5 | block | `URI`, `ARGS` |
| `idor-attacks` | 2 | 2 | **log** | `URI`, `BODY`, `HEADERS`, `COOKIES` |

Two observations that matter more than the individual rules:

- **Sixteen of eighteen are `action: block`**, so they fire on first match regardless of the anomaly threshold. See [How blocking is actually decided](How-Blocking-Is-Decided).
- **Every blocking rule scores at least 5**, which is also the default threshold. Even by the scoring path, one match is enough on a default configuration.

There is no `phase: 3` or `phase: 4` rule in the shipped set, so response inspection is available but unused until you add rules for it.

## `rules-browser-friendly.json`

Same eighteen rules, same scores, same actions. It differs in exactly two target lists:

| Rule | `rules.json` | `rules-browser-friendly.json` |
|---|---|---|
| `sql-injection` | `ARGS`, `HEADERS` | `ARGS` |
| `ssrf-attacks` | `ARGS`, `BODY`, `COOKIES` | `ARGS`, `BODY` |

That is the whole difference. It exists because ordinary browser traffic carries header and cookie values that the SQL and SSRF patterns can match, which is what produced the "vanilla Chrome gets a 403" report in [#52](https://github.com/fabriziosalmi/caddy-waf/issues/52). If your false positives come from headers or cookies rather than from query parameters, this file is the smaller change than editing patterns.

## The `rules/` menu

Thirteen single-topic bundles, 96 rules in total:

`authentication` · `graphql` · `hpp` · `insecure-deserialization` · `lfi` · `rce` · `rfi` · `sql-injection` · `ssrf` · `ssti` · `vulnerability` · `xss` · `xxe`

They are a menu, not an expansion pack. `rules.json` does not include them, and loading one does not add to it unless you say so:

```caddyfile
waf {
    rule_file rules.json
    rule_file rules/graphql.json
    rule_file rules/xxe.json
}
```

`rule_file` is repeatable and the sets are concatenated.

### Duplicate IDs are dropped, quietly

Rule IDs are tracked across every file you load, and a repeat is discarded rather than merged. Two IDs currently exist in both places, `ssrf-internal-ip` and `ssrf-reserved-ip`, so loading `rules.json` alongside `rules/ssrf.json` produces:

```
Duplicate rule ID 'ssrf-internal-ip' at index 0
Duplicate rule ID 'ssrf-reserved-ip' at index 1
```

The first file wins. This appears at debug level, so with the default log level you get no indication that two rules from the second file were skipped. It is harmless here, since the definitions are equivalent, but it is worth knowing if you maintain your own bundles and reuse IDs.

### They compile, as of v0.4.14

Earlier releases shipped bundles that were broken as written: `lfi.json` and `rce.json` did not parse as JSON at all, and several patterns used constructs RE2 does not implement, so the rules were inert. That audit is [#172](https://github.com/fabriziosalmi/caddy-waf/issues/172), with [#161](https://github.com/fabriziosalmi/caddy-waf/issues/161) on a lookbehind in `authentication.json`.

Checked at v0.4.14 by parsing each file and compiling every pattern with Go's `regexp`: all thirteen bundles parse, and all 96 patterns compile, as do `rules.json` and `rules-browser-friendly.json`. A test in `rules/bundle_fixes_test.go` now guards this.

## Writing your own rules

The schema and the target identifiers are on the [rules page](https://www.caddy-waf.com/rules). Two constraints that trip people up, both consequences of RE2:

- **No backreferences and no lookaround.** `(?=…)`, `(?!…)`, `(?<=…)`, `(?<!…)` and `\1` are not supported. A pattern using them fails to compile and the rule does not run. Anything requiring "X not followed by Y" needs a different formulation, or is not expressible as one regex.
- **Repeat counts are capped at 1000.** `^.{5000,}$` is rejected with `invalid repeat count`. Express a longer minimum as concatenated bounded repeats rather than one large count.

The upside of RE2 is the reason for the limits: matching is linear in the input, so a hostile request cannot cause catastrophic backtracking.

Rule files are watched and hot-reloaded on change, which makes iterating on a pattern fast. What each reload does and does not cover is documented in the [dynamic updates matrix](https://www.caddy-waf.com/dynamicupdates).
