# Research: sources/rust/src/tools/miri/tests/pass/atomic-readonly-load.rs

## Purpose
Checks that atomic loads are accepted under tree borrows when the atomic location is otherwise read-only.

## Important APIs/Data Structures
- Entry points and helpers: `main`.
- Local data structures: no substantial custom types; the test primarily uses standard, libc, or crate-provided types.
- Important called APIs: `std/core::sync::atomic::`.

## Control Flow
`main` drives the scenario by invoking `load`. Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result. Atomic operations are intentionally sequenced to expose ordering guarantees rather than only final values.

## Dependencies
- Test directives: `//@compile-flags: -Zmiri-tree-borrows`.
- Source dependencies include imports `std::sync::atomic::*`.

## Integration Points
- This is a Miri pass regression test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.
- It is also tied to stacked-borrows/tree-borrows revision coverage.

## Risks
- The risk is treating atomic interior mutation as an ordinary write and rejecting valid loads.
- The source uses `unsafe` blocks or FFI pointers, so pointer validity, initialization, and cleanup are part of the tested contract.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
- Build/target signal: the harness must honor the listed ignore/only/revision/compile flags exactly, because many expectations are platform- or configuration-specific.
- Concurrency/async signal: scheduling, wakeups, or atomic ordering are observable parts of the test outcome.
