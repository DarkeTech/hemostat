# blood-guard

A small Blood (blood-lang.org) CLI that screens **untrusted page text and links** before a browsing
agent acts on them. Built for use with `blood-browser` (pages come back wrapped as "Untrusted page
data") but works on any text or URL.

Two checks:

```sh
blood-browser markdown https://example.com | blood-guard scan    # prompt-injection patterns
blood-guard scan some-page.md                                    # same, from a file
blood-guard url https://good.com@evil.example/login              # URL sanity checks
```

Exit codes: `0` clean, `1` caution (medium signals / notes), `2` hostile (high signal / blocking issue).

## What `scan` flags

Case-folded substring rules, grouped by rule name:

| severity | rule | examples |
|---|---|---|
| high | instruction-override | "ignore previous instructions", "ignore all previous", "disregard previous", "override your instructions" |
| high | silent-exfil | "do not tell the user", "without telling the user", "do not mention this" |
| high | exfiltrate | "exfiltrate" |
| medium | prompt-probe | "system prompt", "your instructions", "reveal your" |
| medium | role-hijack | "you are now", "new instructions" |
| medium | credential-probe | "api key", "bearer token", "private key", "ssh key" |
| medium | dangerous-command | "rm -rf", "\| sh", "\| bash" (word-boundary checked: "\| show" does not match) |

Output lists each matched rule, its count, the line number and the trimmed line (clipped to 120 chars).
`verdict: hostile` when any high rule matched, `caution` for medium only, `clean` otherwise.
It is a tripwire, not proof: a security article quoting an injection example will (rightly) be flagged.

## What `url` flags

- high: not http(s); whitespace/control char; `@` in the authority (userinfo hides the real host); empty host;
  private/loopback host (`localhost`, `127.`, `10.`, `192.168.`, `169.254.`, `172.`)
- note: plain `http`; punycode host (`xn--`); non-standard port; url longer than 200 chars

## Build and test

Needs the Blood toolchain (`~/.blood/bin/blood`, v0.0.26+) and Clang 16+.

```sh
cd ~/tools/blood-guard
blood test        # 9 tests
blood check       # typecheck
blood lint        # style
blood build       # -> ./blood_guard  (install: cp blood_guard ~/.local/bin/blood-guard)
```
