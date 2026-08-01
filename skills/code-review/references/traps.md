# Traps

Read only the section matching the diff. Same rules as always: flag it only if this change introduces
it, only with a demonstrated failure, and never if the repo's tooling already reports it.

## Python

- Mutable default argument — `def f(x, acc=[])` shares `acc` across every call.
- Bare `except:` catches `KeyboardInterrupt`; a handler that swallows without logging or re-raising.
- Mutable class attribute used as instance state — shared across all instances.
- Late-binding closures in a loop; `is` used for value comparison.
- `asyncio`: blocking call inside a coroutine; a task created and never awaited (its exception vanishes);
  sequential `await` in a loop where `gather` was meant.
- `yaml.load` without `SafeLoader`, or `pickle` on untrusted input — both are code execution.
- f-string inside a SQL query or a `subprocess` argument. Float for money.

## JavaScript / TypeScript

- `any`, or `as unknown as T` — a claim nobody verified. `!` asserting an invariant the code doesn't hold.
- `fetch` without checking `response.ok` — it rejects only on network failure, so a 500 resolves happily.
- Floating promise (not awaited, not caught). `forEach` with an async callback awaits nothing.
- `await` in a loop over independent work; or `Promise.all` where one rejection shouldn't abandon the rest.
- `||` where `??` was meant, so `0` and `""` take the wrong branch.
- `JSON.parse` on untrusted input with no shape validation; prototype pollution via `__proto__`.
- `innerHTML` / `dangerouslySetInnerHTML` with any interpolated value.
- React: wrong or missing `useEffect` deps; an effect setting state it depends on; missing cleanup for
  subscriptions, timers, listeners; array index as `key` on a reorderable list.
- `Number` for a 64-bit backend ID — silent precision loss past 2^53.

## Go

- Ignored error — every `_ =` is a decision that needs a reason.
- `defer` inside a loop accumulates until function exit.
- Goroutine leak: no exit signal, a send nobody reads, a `context` not propagated or not honored.
- Nil map write. Slice aliasing — `append` may share backing memory.
- `err` shadowed by `:=` in an inner scope, so the outer check never sees it.
- A non-nil error interface holding a nil concrete pointer — `err != nil` is true.
- Mutex copied by value via a value receiver.

## Rust

- `unwrap`/`expect` on a fallible production path. `unsafe` without a comment proving its invariant.
- Blocking call inside async; `.await` while holding a `std::sync` guard.
- `clone()` in a hot path to sidestep a borrow the design should resolve.
- Overflow semantics differing between debug and release — be explicit with `checked_`/`saturating_`.

## Java / Kotlin

- Resource not in try-with-resources / `use`. `equals` without `hashCode`.
- Mutable state in a singleton or static field under concurrency.
- Hibernate N+1 from a lazy association touched in a loop; an entity leaked past its session.
- Kotlin: `!!`; a Java platform type assumed non-null; blocking I/O in a suspend function without
  `withContext(IO)`.

## SQL and migrations

- String-concatenated query. New filter, join, or sort on an unindexed column. Missing `LIMIT`.
- Non-concurrent index build or a lock-taking `ALTER` on a large live table.
- Irreversible migration with no down path; a column dropped or renamed while the previous code version
  is still running mid-rollout.
- A transaction boundary that doesn't cover all the writes that must be atomic together.

## Shell

- Missing `set -euo pipefail`. Every `$var` that isn't `"$var"` is a word-splitting bug.
- `rm -rf "$dir/"` where `$dir` may be empty. Parsing `ls`. Exit status lost through a pipe.
- A secret passed as a command-line argument — visible in the process table.

## Infrastructure as code

- A plaintext secret in a manifest or a committed `.tfvars`. `*` on an IAM action or resource.
- A bucket, database, or port open to `0.0.0.0/0`. No resource limits or health check on a container.
- An unpinned image tag or module version. A plan that *replaces* rather than updates a stateful resource.

## Dependency changes

A new dependency is a permanent liability, and review is the cheapest place to decline it. Does the
existing stack already do this? Is it maintained, license-compatible, free of known CVEs, and is the
name actually the one intended — typosquats are real.

An upgrade is a behavior change nobody on the team wrote, and bulk bumps are the riskiest diff in most
repos:

- Read the changelog, not the version number. Semver is a promise, not a guarantee.
- One dependency per change. When a bulk bump breaks the build, you've lost which package did it.
- Verified by a green suite before *and* after, not by "it installed". Thin coverage around the
  dependency's behavior is itself the finding.
- Review the lockfile diff, not just the manifest — most of what ships was chosen by nobody. Commit it,
  never hand-edit it.
