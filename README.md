# chaos-qa

**Adversarial QA for Claude Code — a suite of skills that break your project on purpose, judge whether the behavior is actually *correct*, and turn every real bug into a regression test.**

> Unit tests prove the happy path the author imagined. They pass while the tool
> still returns the wrong answer, leaks a secret, cries wolf on clean input, or
> exits `0` on failure. `chaos-qa` finds the bugs that **survive a green test
> suite** — the ones that only show up under hostile, weird, real-world use.

## Why it exists (it found real bugs)

Built after a scanner with 49 passing tests flagged **129 false positives** on a
clean repo in real use. Pointed at another tool — a CLI with **49 green tests** —
`chaos-qa` immediately surfaced 4 genuine bugs, including a **broken exit-code
contract** (config errors dumped a stack trace and exited `1` instead of the
documented clean-error `2`, so CI couldn't tell a broken config from a real
failure) and an `approve` path that **silently corrupted committed baseline
metadata**. Every one was confirmed, reproduced, and turned into a regression
test. None were caught by the existing suite.

That's the thesis: **tests prove the happy path; usage finds the false
positives.** This makes "usage" systematic.

## The one idea: judge, don't crash-check

A crash is the easy finding. The valuable ones are behavioral — a *wrong result*,
a *false positive/negative*, a *wrong exit code*, a *broken promise* ("never
prints a secret", "idempotent", "offline"), a *silent failure*, a *hang*. So for
every probe the skills ask: **given what this tool promises, is this the correct
behavior?** — which is why the first step is always to extract the project's
contract, and why every confirmed bug becomes a regression test that asserts the
*observable* behavior (the resolved exit code, the masked output), never an
implementation detail.

## The suite

A small family of single-purpose skills + a thin orchestrator. Each is
independently invokable; the orchestrator runs the whole battery and synthesizes
one ranked report.

| Skill | What it does |
|---|---|
| **`chaos-qa`** | Orchestrator — runs the full battery on a project and produces one ranked bug report + regression tests. |
| **`chaos-inputs`** | Hostile/edge/malformed/unicode/**injection** inputs against every command, flag, and parameter — where parsing & validation break. |
| **`chaos-invariants`** | The project's *own promises*: exit codes, never-leak-a-secret, idempotency, determinism, offline/read-only claims, and **no false positive on clean input** (the trust-killer). |
| **`chaos-faults`** | Fault injection & concurrency: kill mid-operation, corrupt state/config, missing deps, N concurrent runs, races. |
| **`chaos-dogfood`** | Real usage: run the tool on messy real repos/data and on your *other* tools — where cross-tool disagreement pinpoints a real bug. |

## Install

### As a Claude Code plugin (recommended)

```
/plugin marketplace add keithalindsay/chaos-qa
/plugin install chaos-qa@chaos-qa
```

Then just ask Claude to `chaos-test <project>` (or invoke a focused skill like
`chaos-faults` directly). The `chaos-qa` skill triggers on phrasings like "chaos
test", "stress test", "QA this", "find bugs in", "harden", "will this hold up in
real use", or "make sure my projects actually work".

### Manually

Clone and copy the skills into your Claude skills directory:

```bash
git clone https://github.com/keithalindsay/chaos-qa
cp -r chaos-qa/skills/* ~/.claude/skills/          # personal, all projects
# or, per-project:
cp -r chaos-qa/skills/* /path/to/your/project/.claude/skills/
```

## How it works

Every run follows one loop (owned by the orchestrator; the focused skills add only
their attack taxonomy):

1. **Understand the contract** — read the README/`--help`/entrypoints; write down
   what the tool *promises* (inputs, outputs, exit codes, invariants).
2. **Probe** — throw the relevant chaos at every part of the surface.
3. **Judge** each outcome against the contract (not "did it crash").
4. **Confirm & rank** — reproduce from a clean state; rank by blast radius.
5. **Regress** — add a test (in the project's own framework) that fails now and
   guards the fix, asserting the observable invariant.
6. **Report** — contract, ranked findings (with repro), verified-correct areas,
   and coverage gaps (so "no bugs found" can't hide "not exercised").

It works across languages and project types (CLIs, MCP servers, libraries, web
apps) because the judgment — not a fixed harness — is what does the work.

## Requirements

Claude Code (skills are Markdown instructions Claude follows; no runtime deps).
The skills spin up throwaway temp dirs for scratch inputs and clean them up; they
don't touch your real data.

## License

MIT © 2026 Keith Lindsay
