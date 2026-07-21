---
name: chaos-qa
description: >-
  Run a full adversarial QA battery on a software project — happy path AND the
  ways it breaks — and turn every real bug into a regression test. Use this
  whenever the user wants to "chaos test", "stress test", "QA", "properly test",
  "find bugs in", "harden", "break", or "verify" a project, tool, CLI, MCP
  server, library, or app, or asks "what am I missing" / "will this hold up in
  real use". Orchestrates the focused chaos-inputs, chaos-invariants,
  chaos-faults, and chaos-dogfood skills and synthesizes one ranked bug report.
  Reach for this even when the user just says "test everything" or "make sure my
  projects actually work" — real usage breaks things unit tests pass.
---

# chaos-qa — adversarial QA that judges, not just crashes

Unit tests prove the happy path the author imagined. They pass while the tool
still cries wolf on messy real input, leaks a secret, returns the wrong answer,
or over-flags a clean case. The whole point of this battery is to find the bugs
that **survive a green test suite** — and the only way to do that is to run the
thing against hostile, weird, real-world conditions and then *judge whether the
behavior is actually correct*, not just whether it crashed.

## The one idea that matters: judge, don't crash-check

A crash is the easy finding. The valuable findings are behavioral:
- **wrong result** (right shape, wrong answer),
- **false positive / false negative** (flags a clean input; misses a real one),
- **wrong exit code** (says success on failure, or vice-versa),
- **contract violation** (a stated promise broken — e.g. "never prints a secret", "idempotent", "offline"),
- **silent failure** (does nothing, exits 0, tells no one),
- **hang / unbounded work** on adversarial input.

For every probe, ask: *given what this tool promises, is this the correct
behavior?* If you can't answer without knowing the contract, you haven't done
step 1.

## The loop (shared by every chaos-* skill)

1. **Understand the target & its contract.** Read the README, `DESIGN.md`,
   `--help`, entrypoints, and tests. Write down, explicitly, *what it promises*:
   inputs, outputs, exit codes, invariants ("offline", "masks secrets", "idempotent"),
   and what "correct" looks like. You cannot judge output you don't have a contract for.
2. **Probe.** Each focused skill contributes a different attack strategy (below).
3. **Judge each outcome** against the contract (the idea above).
4. **Confirm & rank.** Reproduce each candidate finding from a clean state with an
   exact command. Rank by blast radius: data-loss / secret-leak / crash > wrong
   result > false positive / noise > cosmetic. Drop the ones that turn out correct.
5. **Regress.** For every *confirmed* bug, add a test to the project — in its own
   framework (vitest/pytest/…) — that fails now and will guard the fix. A bug
   without a regression test comes back. **Assert the observable invariant, not
   the fix site:** when the fix could live in several places (e.g. an exit-code
   could be mapped in the handler or in `cli.ts`), the test should assert the
   contracted behavior the *user* sees (the resolved exit code, the masked
   output, the clean error) — never an implementation detail. That way the test
   stays true however the author chooses to fix it.
6. **Report** (structure below).

> **When running the full battery** (via this orchestrator), you do steps 1, 4,
> 5, and 6 **once** here — the focused sub-skills below contribute only their
> **attack taxonomy** (step 2). Read a sub-skill for *what to throw*, not to
> re-run the loop. (Run standalone, a sub-skill does own the whole loop.)

## What each focused skill covers

Invoke these as sub-steps (they're also usable standalone). Run them across the
project's real surface — every command, flag, tool, and public function.

- **chaos-inputs** — hostile/edge/malformed input: empty, huge, unicode/emoji,
  binary, deeply nested, boundary values, injection payloads, wrong types, and
  values that *look* valid but aren't. Where the parser and validation break.
- **chaos-invariants** — assert the project's *own promises*: exit-code contract,
  never-leak-a-secret, idempotency, determinism, offline-when-claimed, and
  **no false positive on obviously-clean input** (the failure mode that makes a
  tool untrustworthy). This is where "green tests, wrong behavior" bugs live.
- **chaos-faults** — fault injection & concurrency: kill mid-operation, corrupt
  or truncate state/config, remove a dependency, exhaust a resource, and run N
  invocations at once. Where cleanup, locking, and recovery break.
- **chaos-dogfood** — real usage: run the tool on messy real repos/data and on
  your *other* tools (cross-tool). This is how the highest-signal bugs are
  actually found — the ones no synthetic fixture would produce.

## How to run the full battery

1. Do step 1 (contract) **once** and share it with the sub-skills — they all need it.
2. Run each focused skill against the target. Prefer breadth: cover every
   entrypoint/flag/tool, not just the obvious one. If you have subagents, fan the
   four modes out in parallel; otherwise run them in sequence.
3. Merge and de-duplicate findings (the same bug often shows up from two angles).
4. Synthesize one report.

## Report structure

```
# Chaos-QA report: <project>
## Contract (what it promises)
  - <inputs / outputs / exit codes / invariants, in one tight list>
## Findings (ranked, most-severe first)
  ### [SEV] <one-line title>  · mode: inputs|invariants|faults|dogfood
  - What's wrong: <the behavioral defect, not "it crashed">
  - Repro: <exact commands from a clean state>
  - Expected vs actual: <contract-anchored>
  - Regression test: <path added / to add>
## Verified-correct (probed, behaved right) — brief, so coverage is visible
## Coverage gaps (surface not reached, and why)
```

Always show **verified-correct** and **coverage gaps** — a report that only lists
bugs hides how much was actually exercised, and silent gaps read as "all clear"
when they aren't.

## Judgment guardrails

- **Confirm before reporting.** Re-run from a clean state. A finding you can't
  reproduce is a note, not a bug.
- **Don't invent severity.** A cosmetic help-text typo is not a critical.
- **Prefer fixing the class, not the instance.** If empty-string breaks one flag,
  it probably breaks others — probe them before declaring victory.
- **Leave the repo as you found it** unless the user asked for fixes; chaos runs
  create temp dirs, scratch repos, and junk input — clean them up.
