---
name: chaos-dogfood
description: >-
  Find the highest-signal bugs by using a tool for real — run it on messy real
  repos/data and on your OTHER tools (cross-tool), then judge whether every
  output is actually correct. Use when the user wants to "dogfood", "use it for
  real", "run it on real data", "test it on my other projects", "does it work in
  practice", or as the real-usage stage of a chaos-qa run. This is how real bugs
  (that synthetic fixtures never produce) are actually found.
---

# chaos-dogfood — use it for real, then judge every result

The two best bugs are usually found not by a fixture but by pointing a tool at
something real and messy and noticing the output is *wrong*. A secret scanner run
on an actual 800-file repo. An MCP auditor run on a real MCP server. The synthetic
demo passes; reality doesn't. This skill is that: real inputs, real cross-tool
usage, and — the part that matters — **judging every result against what you know
is true**, because on real data you often *know the right answer* and can catch a
confident wrong one.

## Find real inputs

Don't synthesize — go find messy, real material the tool is meant to handle:

- **Real repos/data on the machine:** other projects, large docs, real configs,
  actual git histories. Bigger and messier than any fixture, full of the
  placeholders, edge cases, and noise real users have.
- **Your other tools (cross-tool):** run each tool on the others. A secret scanner
  on every repo. An MCP auditor on your MCP servers. A linter on your codebases.
  Cross-tool runs pit two independent judgments against each other — where they
  *disagree*, exactly one is wrong, and that disagreement is a bug in one of them.
- **A known-answer case:** an input where you already know the correct output (a
  repo you know is clean; a server you know has one planted issue). Now you can
  grade the tool absolutely, not just "did it run."

## Run it as a user would, then judge

Run the documented real-world command — not the demo, not the test harness. Then
look at every result and ask the question fixtures can't force you to ask: *is
this right?*

- On a case you know is **clean**, did it stay quiet — or cry wolf? (Count the
  false positives; a pile of them on clean input is the finding.)
- On a case you know is **bad**, did it catch the real thing — with the right
  severity, not a wrong or inflated label?
- Where two tools **disagree** about the same artifact, dig in until you know
  which is wrong.
- Does the output *mean* what it says (right count, right location, right answer),
  or is it plausible-but-wrong?
- Did anything real break that the demo hid — a slow path, a timeout, a
  format the fixture never had?

## Turn findings into guards

Every confirmed bug becomes a regression test **built from the real input that
exposed it** — reduced to the smallest reproducing case and added to the project's
suite (assemble any secret-shaped test data at runtime so you don't commit a
verbatim secret). Rank by blast radius. And name the coverage you *couldn't*
reach, so "no bugs found" doesn't masquerade as "fully exercised."

## Why this outranks synthetic testing

Fixtures are clean by construction and encode the author's assumptions — so they
pass while the tool mishandles the inputs the author didn't imagine. Real data
carries the surprises. When a run on real data and a run on a fixture disagree,
trust the real data and fix the tool (or the fixture that lied). This is where
the bugs that matter actually live.
