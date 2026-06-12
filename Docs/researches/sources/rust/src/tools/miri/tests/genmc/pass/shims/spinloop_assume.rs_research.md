# Research: sources/rust/src/tools/miri/tests/genmc/pass/shims/spinloop_assume.rs

## Purpose

Miri-GenMC shim coverage for spinloop_assume.rs. It focuses on standard synchronization or scheduling shims under GenMC so the interpreter can model blocking, wakeups, or assumptions soundly.

## Important APIs/Data Structures

- Shared/static state: `X`: `u64`; `FLAG`: `AtomicU64`.
- Important local functions: `spin_until_unbounded`, `spin_until`, `miri_start`.
- Atomic operations used: `load`, `store`; orderings present: `Acquire`, `Release`.

## Control Flow

- Entry is `miri_start`, exported with `#[unsafe(no_mangle)]` for the Miri harness rather than using normal Rust `main`.
- It creates 3 pthread closure site(s), joins them with the GenMC utilities when required, then inspects final shared state.
- Local functions visible in this file: `spin_until_unbounded`, `spin_until`, `miri_start`.

## Dependencies

- Depends on the local Miri GenMC test utility module for pthread spawning, joining, stderr helpers, and assumptions.
- Depends on the local Miri test utility module for helper shims such as `miri_genmc_assume`.
- Rust imports include `use std::sync::atomic::AtomicU64`, `use std::sync::atomic::Ordering::*`, `use crate::genmc::*`, `use crate::utils::*`.

## Integration Points

- Integrated into the Miri GenMC compiletest suite; revisions and stderr normalization compare explored executions and verification summaries.
- The file is intentionally small and self-contained so the model checker can enumerate all relevant interleavings.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Uses `static mut` shared state; correctness depends on the modeled synchronization and the test harness controlling interleavings.
- Memory-order changes can silently alter the set of allowed executions, so any edit must be checked against the intended litmus outcome.
- Manual `miri_genmc_assume(false)` pruning is a performance-sensitive contract; using it on a path with side effects would hide real executions.

## Test/Build Signals

- Compiletest directives: `//@ revisions: bounded123 bounded321 replaced123 replaced321`; `//@compile-flags: -Zmiri-genmc-verbose`; `//@normalize-stderr-test: "Verification took .*s" -> "Verification took [TIME]s"`.
- Revision/output baselines include `sources/rust/src/tools/miri/tests/genmc/pass/shims/spinloop_assume.bounded123.stderr`, `sources/rust/src/tools/miri/tests/genmc/pass/shims/spinloop_assume.bounded321.stderr`, `sources/rust/src/tools/miri/tests/genmc/pass/shims/spinloop_assume.replaced123.stderr`, `sources/rust/src/tools/miri/tests/genmc/pass/shims/spinloop_assume.replaced321.stderr`.
- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
- In-file validation points include `std::process::abort();`.
