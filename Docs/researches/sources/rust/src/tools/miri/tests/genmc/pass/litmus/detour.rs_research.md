# Research: sources/rust/src/tools/miri/tests/genmc/pass/litmus/detour.rs

## Purpose

Translated from GenMC's "litmus/detour" test. It exercises Miri-GenMC exploration of weak-memory executions for this litmus pattern and records the outcomes that should remain allowed for a passing run.

## Important APIs/Data Structures

- Shared/static state: `X`: `AtomicI64`; `Y`: `AtomicI64`; `Z`: `AtomicI64`; `A`: `i64`; `B`: `i64`; `C`: `i64`.
- Important local functions: `miri_start`.
- Atomic operations used: `load`, `store`; orderings present: `Relaxed`.

## Control Flow

- Entry is `miri_start`, exported with `#[unsafe(no_mangle)]` for the Miri harness rather than using normal Rust `main`.
- It creates 3 pthread closure site(s), joins them with the GenMC utilities when required, then inspects final shared state.
- Local functions visible in this file: `miri_start`.

## Dependencies

- Depends on the local Miri GenMC test utility module for pthread spawning, joining, stderr helpers, and assumptions.
- Rust imports include `use std::sync::atomic::AtomicI64`, `use std::sync::atomic::Ordering::*`, `use crate::genmc::*`.

## Integration Points

- Integrated into the Miri GenMC compiletest suite; revisions and stderr normalization compare explored executions and verification summaries.
- The file is intentionally small and self-contained so the model checker can enumerate all relevant interleavings.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Uses `static mut` shared state; correctness depends on the modeled synchronization and the test harness controlling interleavings.
- Memory-order changes can silently alter the set of allowed executions, so any edit must be checked against the intended litmus outcome.

## Test/Build Signals

- Compiletest directives: `//@revisions: join no_join`.
- Revision/output baselines include `sources/rust/src/tools/miri/tests/genmc/pass/litmus/detour.join.stderr`, `sources/rust/src/tools/miri/tests/genmc/pass/litmus/detour.no_join.stderr`.
- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
- In-file validation points include `if !matches!((A, B, C), (0, 1, 0) | (0, -1, 0) | (0, 1, 1) | (0, -1, -1)) {`; `std::process::abort();`.
