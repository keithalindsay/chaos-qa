# chaos-qa

**Adversarial QA for Claude Code — a suite of skills that break your project on purpose, judge whether the behavior is actually *correct*, and turn every real bug into a regression test.**

> Unit tests prove the happy path the author imagined. They pass while the tool
> still returns the wrong answer, leaks a secret, cries wolf on clean input, or
> exits `0` on failure. `chaos-qa` finds the bugs that **survive a green test
> suite** — the ones that only show up under hostile, weird, real-world use.

## Track record — real repos, real bugs

Pointed at six real projects — **each with a green test suite** — `chaos-qa`
found confirmed bugs in **every one**:

| Repo | Passing tests | Bugs found | The worst one |
|---|---:|---:|---|
| `git-secret-scan` | 120 | 4 | `--min-severity` silently **bypassed the gate** → "SAFE" on a leaked secret |
| `mcp-audit` | 55 | 4 | a server that **errored on introspection** was reported "all clear", exit 0 |
| `agent-memory-mcp` | 49 | 4 | `forget("%")` **wiped the entire memory** (unescaped SQL `LIKE`) |
| `prompt-regression` | 49 | 4 | config error dumped a stack trace + exited `1` not `2` — **broke its CI contract** |
| `swarm-sync` | 500+ | 1 | *(concurrency core held: 24 concurrent writers → one winner, every time)* |
| `flag-football-playbook` | 0 | 2 | corrupt saved data → **blank-screen crash on load** |

**~780 passing tests across the suites. 19 confirmed bugs — one in every repo —**
each reproduced from a clean state and captured as a regression test. The pattern
is the whole point: **the biggest, greenest suites hid the worst bugs.** A gate
that greenlights a secret, a memory tool that erases itself, an auditor that says
"all clear" when it never saw the tools — none of these crash, none fail a unit
test, and all of them ship. (Two of the bugs were *over-corrections from a
previous fix* — the harness caught regressions its own author had just introduced.)

That's the thesis: **tests prove the happy path; usage finds the rest.** This
makes "usage" systematic — and turns every finding into a permanent guard.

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
