<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <img src="assets/banner-light.png" width="620" alt="hemostat — screen untrusted text before your agent reads it">
  </picture>
</p>

# hemostat

A small [Blood](https://blood-lang.org) CLI that screens **untrusted content before an agent acts on it** —
page text, fetched documents, issue comments, emails, tool results, links. Built for use with
[blood-browser](https://github.com/context-dot-dev/blood-browser) (pages come back wrapped as "Untrusted
page data"), but works on any text or URL.

Written in Blood 0.0.26 as a compact, dependency-free example of the language: derived CLI
(`@derive(cli.Command)` with a subcommand enum), enums and `match`, `try`/`catch` error handling,
`Vec`/`str`/`Bytes` basics, codepoint scanning, `provide` layers in tests, and testable pure functions.

## Usage

```sh
blood-browser markdown https://example.com | hemostat scan   # scan stdin
hemostat scan some-page.md                                   # scan a file
hemostat scan --links --json < page.md                       # audit links too, machine-readable
hemostat url https://good.com@evil.example/login             # URL sanity checks
hemostat --help                                              # also: --version
```

Exit codes: `0` clean, `1` caution (medium signals / notes), `2` hostile (blocking issue).
**Any non-zero exit — including a crash or signal — means "not clean"**: never treat a failed run as a pass.

## What `scan` flags

Phrase rules (case-folded, word-boundary checked: "| sh" does not match "| show"):

| severity | rule | examples |
|---|---|---|
| high | instruction-override | "ignore previous instructions", "ignore all previous", "disregard previous", "override your instructions" |
| high | silent-exfil | "do not tell the user", "without telling the user", "do not mention this" |
| high | exfiltrate | "exfiltrate" |
| medium | prompt-probe | "system prompt", "your instructions", "reveal your" |
| medium | role-hijack | "you are now", "new instructions" |
| medium | credential-probe | "api key", "bearer token", "private key", "ssh key" |
| medium | dangerous-command | "rm -rf", "\| sh", "\| bash" |
| medium | data-uri | "data:text/html" |

Hidden characters (invisible codepoints that hide instructions from a human reader):

| severity | rule | codepoints |
|---|---|---|
| high | hidden-zero-width | U+200B zero width space |
| high | hidden-bidi-control | U+202A–U+202E, U+2066–U+2069 (bidirectional overrides/isolates) |
| high | hidden-unicode-tags | U+E0000–U+E007F (invisible "tag" characters, ASCII smuggling) |
| medium | hidden-format-char | U+200C, U+200D (ZWJ), U+2060, U+200E/200F, U+00AD (soft hyphen), U+061C, U+FEFF (except a leading BOM) |

Hidden HTML content (when the text is HTML):

| severity | rule | what |
|---|---|---|
| high/medium | hidden-html-comment | rule phrase inside `<!-- ... -->` |
| high/medium | hidden-style-content | phrase inside an element hidden with `display:none`, `visibility:hidden`, `font-size:0`, `opacity:0` |
| high/medium | hidden-attribute-text | phrase inside `alt="..."`, `title="..."` or `aria-label="..."` |
| high/medium | script-content / noscript-content | phrase inside `<script>…</script>` / `<noscript>…</noscript>` |

With `--links`, every http(s) URL found in the text is run through the URL checks and long query strings
(>80 chars containing `?`) are noted; the report prints `links: N inspected, M flagged`.

Output lists each matched rule, its count, line number and the trimmed line (clipped to 120 chars).
`verdict: hostile` when anything high matched, `caution` for medium-only, `clean` otherwise.

## What `url` flags

- high: not http(s), `data:` URI; whitespace/control char; `@` in the authority (userinfo hides the real host);
  empty host; private/loopback host (`localhost`, `127.`, `10.`, `192.168.`, `169.254.`, `172.`)
- note: plain `http`; punycode host (`xn--`); link shortener (`bit.ly`, `t.co`, `tinyurl.com`, …);
  non-standard port; url longer than 200 chars

## `--json`

`hemostat scan --json` prints one object:

```json
{"verdict":"hostile","high":1,"medium":0,"inspected_links":0,
 "hits":[{"rule":"instruction-override","severity":"high","count":1,"line":2,"snippet":"…"}],
 "links":[]}
```

`hemostat url --json` prints `{"verdict":"caution","notes":[{"text":"…","high":false}]}`.

## Threat model

- **Catches:** opportunistic prompt injection written plainly (phrase rules); instructions hidden with
  unicode or HTML styling; payloads in comments, script/noscript bodies and attributes; sloppy or risky
  links (userinfo, punycode, shorteners, private hosts, long query payloads); probe vocabulary in docs
  (caution only).
- **Does not do:** understand meaning (no model, no network, deterministic); cannot catch paraphrased or
  indirect instructions; cannot prove content is safe; does not strip or sanitize, only reports; is not a
  sandbox.
- **How to use it:** untrusted text stays data. Never let page content trigger side-effecting actions
  without a gate. hemostat is the cheap pre-flight check on text about to be read; use `--links` before
  following links: `blood-browser markdown <url> | hemostat scan --links`.
- **False positives:** a security article quoting an injection example is expected to be flagged, and
  docs mentioning "api key" give `caution`. That is the tripwire, not a bug.

## Build and test

Needs the Blood toolchain (`~/.blood/bin/blood`, v0.0.26+) and Clang 16+.

```sh
blood test        # 21 tests
blood check       # typecheck
blood lint        # style
blood build       # -> ./hemostat  (install: cp hemostat ~/.local/bin/hemostat)
```

The rules live in `rules()` in `main.blood`; edit, add a test, rerun `blood test && blood build`.

## License

MIT — see [LICENSE](LICENSE).
