# Research: sources/rust/src/tools/miri/tests/genmc/pass/shims/mutex_simple.rs

## Purpose

Miri-GenMC shim coverage for mutex_simple.rs. It focuses on standard synchronization or scheduling shims under GenMC so the interpreter can model blocking, wakeups, or assumptions soundly.

## Important APIs/Data Structures

- Shared/static state: `LOCK`: `Mutex<u64>`.
- Important local functions: `miri_start`, `main_`.
- Uses `std::sync::Mutex` to cover lock acquisition, poisoning/deadlock modeling, or unlock behavior under Miri.

## Control Flow

- Entry is `miri_start`, exported with `#[unsafe(no_mangle)]` for the Miri harness rather than using normal Rust `main`.
- It creates 2 pthread closure site(s), joins them with the GenMC utilities when required, then inspects final shared state.
- Local functions visible in this file: `miri_start`, `main_`.

## Dependencies

- Depends on the local Miri GenMC test utility module for pthread spawning, joining, stderr helpers, and assumptions.
- Rust imports include `use std::sync::Mutex`, `use crate::genmc::*`.

## Integration Points

- Integrated into the Miri GenMC compiletest suite; revisions and stderr normalization compare explored executions and verification summaries.
- The file is intentionally small and self-contained so the model checker can enumerate all relevant interleavings.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.

## Test/Build Signals

- Compiletest directives: `//@compile-flags: -Zmiri-genmc-verbose`; `//@normalize-stderr-test: "Verification took .*s" -> "Verification took [TIME]s"`.
- Adjacent expected stderr file exists at `sources/rust/src/tools/miri/tests/genmc/pass/shims/mutex_simple.stderr`.
- Revision/output baselines include `sources/rust/src/tools/miri/tests/genmc/pass/shims/mutex_simple.stderr`.
- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
- In-file validation points include `assert!(LOCK.try_lock().is_err());`; `assert!(LOCK.try_lock().is_ok());`; `assert!(*LOCK.lock().unwrap() == REPS * 6);`.
