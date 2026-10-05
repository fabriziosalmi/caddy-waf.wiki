# How blocking is actually decided

`anomaly_threshold` reads like a sensitivity dial. It is not, or not for the rule set that ships. Understanding why saves a long afternoon of raising it and watching nothing change.

## Two independent paths to a 403

Inside a phase, for every rule that matches, the module blocks if **either** of these is true:

1. the accumulated blocking score has reached `anomaly_threshold`, or
2. the rule's own `action` is `"block"`.

The second condition does not consult the score at all. A rule with `action: block` blocks the first time it matches, whatever its score is and whatever you set the threshold to.

The logs say so explicitly. With `anomaly_threshold 20` and a rule worth 7 points:

```json
{"msg": "REQUEST BLOCKED BY WAF", "total_score": 7, "anomaly_threshold": 20,
 "final_block_reason": "Rule action is 'block'", "explicitly_blocked": true,
 "threshold_exceeded": false, "rule_id": "sql-injection", "status_code": 403}
```

`explicitly_blocked: true` and `threshold_exceeded: false` is the shape to look for. When the threshold is what fired, you get the opposite pair and `"final_block_reason": "Anomaly threshold exceeded"`.

## Which means the threshold rarely decides anything

Of the eighteen rules in the shipped `rules.json`, **sixteen carry `action: block`**. The two exceptions are `crlf-injection-headers` and `idor-attacks`, both `action: log`.

So on a default installation the scoring is effectively binary: one match of any real rule is a 403, and the accumulated score is a number in the log rather than an input to the decision. Raising `anomaly_threshold` from 5 to 20 changes nothing about which requests are blocked, which is exactly what was reported in [#52](https://github.com/fabriziosalmi/caddy-waf/issues/52).

The threshold becomes meaningful when you write or load rules with `action: log` and non-zero scores, so that several weak signals can add up. That is the CRS-style model the mechanism was built for, and it is available; it just is not what the default bundle does.

## The default is 5, not 20

Omit the directive and the effective threshold is **5**:

```json
{"total_score": 7, "anomaly_threshold": 5, ...}
```

Since v0.4.15 the Caddyfile and JSON (Provision) sources share one `defaultAnomalyThreshold = 5`, so the effective default is 5 everywhere; earlier builds initialised the Caddyfile to 5 but fell back to 20 for a JSON config that left the field at zero or negative. Worth knowing because 5 is low enough that a single rule scoring 5 or more, which is all of them, is over the line before the score means anything.

## `log` rules and the advisory score

A rule with `action: log` adds its score to a separate **advisory** score that does not affect the blocking decision:

```
GET /550e8400-e29b-41d4-a716-446655440000   ->  200
{"advisory_score": 2}
```

That is `idor-attacks` matching a UUID in the path, recording 2 points, and letting the request through. Several weak `log` signals cannot silently sum into a 403.

Set `log_scores_block` to restore the legacy behaviour where every matched rule accumulates toward the threshold regardless of its action. Do that only if you have chosen scores deliberately across your rule set, because it turns every advisory signal into a potential block.

## What to change when you get a false positive

In the order that actually helps:

1. **Read the log line and take the `rule_id`.** It names the rule that decided, and `final_block_reason` tells you which of the two paths fired. Without it you are guessing.
2. **If it was `explicitly_blocked: true`, the threshold is not your lever.** Change the rule: edit its `pattern`, narrow its `targets`, or set its `action` to `log` so it records instead of blocking. Rule files are plain JSON and are hot-reloaded on change.
3. **If it was the threshold, then raise it**, and check that the rules contributing to the score deserve their weights.
4. **Consider `rules-browser-friendly.json`** if the false positives come from headers or cookies. It is the same eighteen rules with two narrower target lists. See [The shipped rule sets](Rule-Sets).
5. **Exempt the source rather than the rule** when the traffic is trusted: `whitelist_ip` accepts bare IPs, CIDR ranges and the literal `private_ranges`, and `whitelist_file` reads the same from a file with hot reload.

Removing a rule from the file is also legitimate. A rule you have disabled deliberately is better than a WAF you have turned off because it blocked your own application.

## Phases, briefly

Rules declare a `phase`: 1 for request headers and URI, 2 for the request body, 3 for response headers, 4 for the response body. Phase 1 also runs the IP whitelist, the IP and DNS blacklists, the rate limiter and the geo checks before any rule, in that order.

The practical consequence is that a phase 2 rule requires the body to be read, which is why the module buffers it and restores it for the upstream. That mechanism was broken once, and it is the subject of the first entry in [Field notes](Field-Notes).

The full lifecycle, with the exact precedence, is on the [configuration page](https://www.caddy-waf.com/configuration).
