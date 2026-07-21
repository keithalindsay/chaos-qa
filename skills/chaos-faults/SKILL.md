---
name: chaos-faults
description: >-
  Fault-injection and concurrency testing — break a project's environment and
  timing rather than its inputs: kill it mid-operation, corrupt or truncate its
  state/config, remove a dependency, exhaust a resource, and run many invocations
  at once. Use when the user wants to test "resilience", "recovery", "crash
  safety", "concurrency", "race conditions", "what happens if it dies mid-write",
  locking, or cleanup — or as the fault stage of a chaos-qa run. Finds the bugs
  that only appear when the world misbehaves.
---

# chaos-faults — break the world around the tool

Input tests assume a working environment. Real environments don't cooperate:
processes get killed, disks fill, configs get half-written, two things run at
once, a dependency is missing. The bugs here are corrupted state, leaked locks,
lost data, double-provisioning, and hangs — and they're invisible until the
world misbehaves at the wrong moment. (Use the chaos-qa loop: judge → confirm →
regress.)

## Fault injection

Interrupt the tool at its most dangerous moment and check it recovers *cleanly*
on the next run:

- **Kill mid-operation:** send SIGKILL/SIGTERM while it's writing a file, holding
  a lock, or mid-transaction. Then re-run: does it recover, or is state now
  corrupt / half-written / permanently stuck? Partial writes should never be
  mistaken for complete ones (temp-file-then-rename is the correct pattern —
  verify it, or its absence).
- **Corrupt / truncate state:** hand it a half-written DB, a JSON file cut off
  mid-object, a baseline/cache with garbage, a lockfile from a dead process. It
  should error clearly or self-heal — not crash cryptically or trust the garbage.
- **Missing / wrong dependency:** remove an optional dep it lazy-loads, point it
  at a missing binary/db/socket, unset a required env var. A tool that claims a
  dependency is optional must degrade, not explode.
- **Resource exhaustion:** a full disk (write to a tiny tmpfs), a read-only
  target dir, a huge input near a memory limit, `ulimit` on file descriptors.
  Check the error is honest and nothing is left half-done.
- **Permissions:** a file it can't read, a dir it can't write, a socket it can't
  bind. Clear error, no partial mutation.

## Concurrency & races

Run the same operation many times at once and look for interference:

- **N concurrent invocations** on the same target (same repo, same db, same port,
  same output file). Do they corrupt shared state, collide on a lock, race a
  cache, or double-allocate (two containers on one port, two writers on one file)?
- **Interleaved read/write:** one process reading state while another writes it.
- **Port/PID/temp-file collisions:** does allocation actually reserve, or can two
  runs grab the same resource? (This is exactly the kind of bug lease/locking
  systems exist to prevent — so test *those* especially hard.)
- **Idempotency under concurrency:** two identical requests arriving together
  should not both take effect.

## What counts as a finding

State corruption, data loss, a leaked/never-released lock, a hang, a resource
double-allocated, a partial write treated as complete, or a cryptic crash where a
clean error was owed. Reproduce it (races may need a few tries — note the
flake rate), rank corruption/data-loss highest, and add a regression test — for
races, a test that launches the concurrent operations and asserts the invariant
held. If it's inherently timing-dependent, make the test run the race enough
times to catch it, and say so.

## Safety

Fault tests are destructive by design — always run them against **throwaway
copies** (temp dirs, scratch repos, disposable dbs, a sacrificial port), never
the user's real data or a live service. Clean up every process, temp file, and
scratch dir you spawn.
