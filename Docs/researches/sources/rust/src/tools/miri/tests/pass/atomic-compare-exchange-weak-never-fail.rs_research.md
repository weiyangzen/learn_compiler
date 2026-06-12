# Research: sources/rust/src/tools/miri/tests/pass/atomic-compare-exchange-weak-never-fail.rs

## Purpose
Ensures `compare_exchange_weak` behaves deterministically when Miri is configured with a zero weak-failure rate.

## Important APIs/Data Structures
- Entry points and helpers: `main`.
- Local data structures: no substantial custom types; the test primarily uses standard, libc, or crate-provided types.
- Important called APIs: `std/core::process::abort`, `std/core::sync::atomic::AtomicBool`, `std/core::sync::atomic::Ordering::`.

## Control Flow
`main` drives the scenario by invoking `new`, `load`, `Try`, `compare_exchange_weak`, `is_err`, `abort`. Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result. Atomic operations are intentionally sequenced to expose ordering guarantees rather than only final values.

## Dependencies
- Test directives: `//@compile-flags: -Zmiri-compare-exchange-weak-failure-rate=0.0`.
- Source dependencies include imports `std::sync::atomic::AtomicBool`, `std::sync::atomic::Ordering::*`.

## Integration Points
- This is a Miri pass regression test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.

## Risks
- A failed weak compare-exchange here indicates the configuration flag is not being honored.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
- Build/target signal: the harness must honor the listed ignore/only/revision/compile flags exactly, because many expectations are platform- or configuration-specific.
- Concurrency/async signal: scheduling, wakeups, or atomic ordering are observable parts of the test outcome.
