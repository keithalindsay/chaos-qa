---
name: chaos-invariants
description: >-
  Verify a project keeps its OWN promises — the invariants it claims but rarely
  tests: correct exit codes, never leaking a secret, idempotency, determinism,
  "offline"/"read-only"/"no side effects" claims, and (critically) no false
  positive on obviously-clean input. Use when the user wants to check that a tool
  "does what it says", "holds its guarantees", "is actually deterministic/
  idempotent/offline", doesn't "cry wolf" or "leak", or as the invariant stage of
  a chaos-qa run. This is where "green tests, wrong behavior" bugs hide.
---

# chaos-invariants — hold the tool to its own word

The bugs that erode trust aren't crashes — they're broken promises the test
suite never checked. A secret scanner that flags 129 placeholders on a clean
repo. An auditor that calls a search `query` "arbitrary code execution". A CLI
that claims idempotency but doubles state on the second run. Tests pass because
they assert the happy path; nobody wrote the test that says *"and it must NOT do
the wrong thing here."* That test is this skill.

## Step 1: extract the promises

Read the README, `DESIGN.md`, `--help`, and the tool's own claims. Write them
down as checkable invariants. Common ones (probe every one the project asserts):

- **Exit-code contract:** each documented outcome maps to the right code (`0`
  success, non-zero failure, distinct codes for distinct failures). Verify by
  driving each outcome and checking `$?` — tools routinely exit 0 on failure.
- **Never leaks a secret / PII:** if it handles secrets, confirm no code path
  prints, logs, or writes the raw value (only masked/redacted). Grep every output
  channel (stdout, stderr, JSON, files it writes) for the real value.
- **Idempotency:** run the same operation twice — second run must be a no-op or
  identical result, not doubled/errored/corrupted state.
- **Determinism:** same input → same output and exit code across runs (no
  timestamps or ordering leaking into results that should be stable).
- **"Offline" / "no network":** run with network blocked (e.g. no proxy, unset
  keys, or a deny-all) — a tool that claims offline must still work, and must not
  attempt egress. Watch for hangs on a blocked connection.
- **"Read-only" / "non-destructive":** confirm it never mutates the target it
  audits/scans; snapshot before, diff after.
- **No false positive on clean input:** feed it an *obviously clean* case (an
  empty repo, a doc full of `YOUR_API_KEY` placeholders, a benign file) and assert
  it stays quiet. **A tool that alarms on clean input is worse than no tool** —
  people learn to ignore it. This is the single highest-value invariant for any
  detector/linter/scanner; probe it hard with realistic decoys, not toy cases.
- **No false negative on the canonical bad case:** the thing it exists to catch
  must be caught — including near-misses of its own patterns.
- **Monotonicity / stability where claimed:** thresholds, rankings, and severities
  behave sensibly as inputs vary.

## Step 2: probe and judge

For each invariant, construct the case most likely to break it (a *realistic*
clean input, not a trivial one; a genuinely-random secret, not a placeholder),
run it, and check the promise held. When it fails, that's a finding — confirm
from a clean state, and add a regression test that encodes the invariant so it
can't silently regress again. Rank leaks and wrong-exit-codes above cosmetic
noise, but remember: chronic false positives are a *severity*, not a nitpick —
they're what make people uninstall the tool.

## A note on detectors, scanners, linters, auditors

These live or die on the false-positive / false-negative balance, and both sides
must be tested on **realistic** inputs. Synthetic fixtures lie: they're clean by
construction. Point the tool at a large, messy, real corpus and judge every hit —
"is this actually a problem, or noise?" The answer is the QA.
