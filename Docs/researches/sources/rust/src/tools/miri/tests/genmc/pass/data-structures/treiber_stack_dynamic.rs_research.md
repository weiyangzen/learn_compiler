# Research: sources/rust/src/tools/miri/tests/genmc/pass/data-structures/treiber_stack_dynamic.rs

## Purpose

Translated dynamic Treiber stack stress test for Miri-GenMC. It checks lock-free push/pop interleavings over a manually allocated stack across reader/writer revision counts, including spin-loop-assume variants.

## Important APIs/Data Structures

- Shared/static state: `STACK`: `MyStack`.
- Data types declared here: `Node`, `MyStack`.
- Important local functions: `alloc`, `free`, `clear_stack`, `push`, `pop`, `miri_start`.
- Atomic operations used: `load`, `store`, `compare_exchange`; orderings present: `Relaxed`, `Acquire`, `Release`.
- libc APIs/constants referenced: `pthread_t`.

## Control Flow

- Entry is `miri_start`, exported with `#[unsafe(no_mangle)]` for the Miri harness rather than using normal Rust `main`.
- It creates 2 pthread closure site(s), joins them with the GenMC utilities when required, then inspects final shared state.
- The flow is a sequence of direct OS/libc calls with assertions after each return value, errno/status code, or side effect.
- Local functions visible in this file: `alloc`, `free`, `clear_stack`, `push`, `pop`, `miri_start`.

## Dependencies

- Depends on the local Miri GenMC test utility module for pthread spawning, joining, stderr helpers, and assumptions.
- Depends on the local Miri test utility module for helper shims such as `miri_genmc_assume`.
- Rust imports include `use std::alloc::{Layout, alloc, dealloc}`, `use std::sync::atomic::AtomicPtr`, `use std::sync::atomic::Ordering::*`, `use genmc::*`, `use libc::pthread_t`.

## Integration Points

- Integrated into the Miri GenMC compiletest suite; revisions and stderr normalization compare explored executions and verification summaries.
- The file is intentionally small and self-contained so the model checker can enumerate all relevant interleavings.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Uses `static mut` shared state; correctness depends on the modeled synchronization and the test harness controlling interleavings.
- Memory-order changes can silently alter the set of allowed executions, so any edit must be checked against the intended litmus outcome.
- CAS loops and failed compare-exchange paths can greatly expand GenMC state space or change release-sequence behavior.
- Manual `miri_genmc_assume(false)` pruning is a performance-sensitive contract; using it on a path with side effects would hide real executions.

## Test/Build Signals

- Compiletest directives: `//@ revisions: default_R1W1 default_R1W2 default_R1W3 spinloop_assume_R1W1 spinloop_assume_R1W2 spinloop_assume_R1W3`; `//@compile-flags: -Zmiri-ignore-leaks -Zmiri-genmc-verbose`; `//@normalize-stderr-test: "Verification took .*s" -> "Verification took [TIME]s"`.
- Revision/output baselines include `sources/rust/src/tools/miri/tests/genmc/pass/data-structures/treiber_stack_dynamic.default_R1W1.stderr`, `sources/rust/src/tools/miri/tests/genmc/pass/data-structures/treiber_stack_dynamic.default_R1W2.stderr`, `sources/rust/src/tools/miri/tests/genmc/pass/data-structures/treiber_stack_dynamic.default_R1W3.stderr`, `sources/rust/src/tools/miri/tests/genmc/pass/data-structures/treiber_stack_dynamic.spinloop_assume_R1W1.stderr`, `sources/rust/src/tools/miri/tests/genmc/pass/data-structures/treiber_stack_dynamic.spinloop_assume_R1W2.stderr`, ...
- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
- In-file validation points include `std::process::abort();`.
