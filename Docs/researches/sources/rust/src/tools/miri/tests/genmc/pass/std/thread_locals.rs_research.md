# Research: sources/rust/src/tools/miri/tests/genmc/pass/std/thread_locals.rs

## Purpose

Miri-GenMC standard-library smoke test for thread_locals.rs. It validates that the selected std API can run under GenMC scheduling and synchronization constraints.

## Important APIs/Data Structures

- Shared/static state: `X`: `AtomicPtr<u64>`; `R`: `Cell<*mut u64>`.
- Important local functions: `malloc`, `main`.
- Atomic operations used: `compare_exchange`; orderings present: `SeqCst`.
- Uses Rust thread-local storage declarations/destructors to verify TLS initialization and cleanup behavior.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- It spawns Rust threads and uses joins, yields, or deliberate non-joins to exercise scheduling and cleanup behavior.
- Local functions visible in this file: `malloc`, `main`.

## Dependencies

- Rust imports include `use std::alloc::{Layout, alloc}`, `use std::cell::Cell`, `use std::sync::atomic::AtomicPtr`, `use std::sync::atomic::Ordering::*`.

## Integration Points

- Integrated into the Miri GenMC compiletest suite; revisions and stderr normalization compare explored executions and verification summaries.
- The file is intentionally small and self-contained so the model checker can enumerate all relevant interleavings.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Memory-order changes can silently alter the set of allowed executions, so any edit must be checked against the intended litmus outcome.
- CAS loops and failed compare-exchange paths can greatly expand GenMC state space or change release-sequence behavior.

## Test/Build Signals

- Compiletest directives: `//@compile-flags: -Zmiri-ignore-leaks`.
- Adjacent expected stderr file exists at `sources/rust/src/tools/miri/tests/genmc/pass/std/thread_locals.stderr`.
- Revision/output baselines include `sources/rust/src/tools/miri/tests/genmc/pass/std/thread_locals.stderr`.
- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
