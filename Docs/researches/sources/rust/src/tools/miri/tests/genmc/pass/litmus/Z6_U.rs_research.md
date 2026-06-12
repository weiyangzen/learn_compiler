# Research: sources/rust/src/tools/miri/tests/genmc/pass/litmus/Z6_U.rs

## Purpose

Translated from GenMC's "litmus/Z6.U" test. It exercises Miri-GenMC exploration of weak-memory executions for this litmus pattern and records the outcomes that should remain allowed for a passing run.

## Important APIs/Data Structures

- Shared/static state: `X`: `AtomicU64`; `Y`: `AtomicU64`.
- Important local functions: `miri_start`.
- Atomic operations used: `load`, `store`, `fetch_add`; orderings present: `Relaxed`, `Release`, `SeqCst`.

## Control Flow

- Entry is `miri_start`, exported with `#[unsafe(no_mangle)]` for the Miri harness rather than using normal Rust `main`.
- It creates 3 pthread closure site(s), joins them with the GenMC utilities when required, then inspects final shared state.
- Local functions visible in this file: `miri_start`.

## Dependencies

- Depends on the local Miri GenMC test utility module for pthread spawning, joining, stderr helpers, and assumptions.
- Depends on the local Miri test utility module for helper shims such as `miri_genmc_assume`.
- Rust imports include `use std::fmt::Write`, `use std::sync::atomic::AtomicU64`, `use std::sync::atomic::Ordering::*`, `use crate::genmc::*`, `use crate::utils::*`.

## Integration Points

- Integrated into the Miri GenMC compiletest suite; revisions and stderr normalization compare explored executions and verification summaries.
- The file is intentionally small and self-contained so the model checker can enumerate all relevant interleavings.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Memory-order changes can silently alter the set of allowed executions, so any edit must be checked against the intended litmus outcome.

## Test/Build Signals

- Compiletest directives: `//@revisions: weak sc`; `//@[sc]compile-flags: -Zmiri-disable-weak-memory-emulation`.
- Revision/output baselines include `sources/rust/src/tools/miri/tests/genmc/pass/litmus/Z6_U.sc.stderr`, `sources/rust/src/tools/miri/tests/genmc/pass/litmus/Z6_U.weak.stderr`.
- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
