---
name: chaos-inputs
description: >-
  Attack a project's inputs — every command, flag, argument, tool parameter, and
  public function — with hostile, malformed, and edge-case values to find where
  parsing and validation break. Use when the user wants to "fuzz", "test with bad
  input", "find edge cases", "test validation", "throw garbage at", or harden the
  input handling of a CLI, MCP server, parser, API, or library. Also use as the
  input-attack stage of a broader chaos-qa run.
---

# chaos-inputs — break the parser, not your patience

Most input bugs aren't "it crashed on garbage." They're **"it accepted garbage
and did something wrong"** — silently truncating, misparsing, injecting, or
returning a confident wrong answer. So for each malformed input, judge the
*result*, not just whether it threw. (See chaos-qa for the shared judge → confirm
→ regress loop; do that here too.)

## First, map the input surface

List every place input enters: each subcommand, every flag/option (and their
combinations), positional args, stdin, config files, environment variables, and
for a library, every exported function's parameters. For an MCP server, every
tool's parameters. You're going to hit all of them — coverage is the point.

## The attack taxonomy

Apply these to each input, biased toward the ones the type invites (a path field
wants traversal; a number wants overflow; a string that gets interpolated wants
injection):

- **Emptiness & absence:** `""`, whitespace-only, missing required arg, `null`/
  `None`, empty file, empty stdin, empty array/object.
- **Size extremes:** a 10 MB string, a 100k-item list, a 50-level-deep nested
  object, a 1-char value where more is expected, zero-length vs off-by-one at
  every documented boundary (min-1, min, max, max+1).
- **Encoding & charset:** unicode (combining marks, RTL, zero-width), emoji,
  invalid UTF-8, NUL bytes, CRLF vs LF, BOM, homoglyphs, control characters.
- **Type confusion:** string where number expected (and vice-versa), `"true"` vs
  `true`, negative/float/`NaN`/`Infinity`, array where scalar expected, a number
  that overflows.
- **Structural malformation:** truncated/invalid JSON/YAML/TOML, duplicate keys,
  wrong-but-parseable shape, extra unexpected fields, a valid file of the wrong
  *kind*.
- **Injection (where the value flows into something):** shell/`;`/`$()`/backticks
  into command builders, SQL, path traversal (`../../etc/passwd`), format strings
  (`%s`/`{}`), regex-DoS (`(a+)+`), template/prompt injection for LLM-facing tools,
  URLs to `localhost`/metadata IPs/`file://`.
- **Flag/arg abuse:** unknown flags, conflicting flags together, a flag value that
  looks like another flag (`--out --config`), repeated flags, `--` handling,
  extremely long values.
- **Looks-valid-but-isn't:** a plausible key with a bad checksum, a well-formed
  record with an impossible value, a placeholder that a naive check treats as real.

## What counts as a finding

- Crash / stack trace surfaced to the user (should be a clean error).
- **Accepted and mishandled** — the dangerous one: wrong result, silent
  truncation, successful injection, a traversal that reads outside the sandbox.
- Wrong exit code (garbage in → exit 0), or an error message that misleads.
- Unbounded time/memory on a small adversarial input (ReDoS, quadratic blowup).

Confirm each from a clean state, rank by blast radius (injection/traversal >
wrong-result > ugly-error), and add a regression test in the project's framework
for every confirmed one. A crash that's *supposed* to be a clean rejection is
only a bug if the rejection is missing or wrong — check the contract first.
