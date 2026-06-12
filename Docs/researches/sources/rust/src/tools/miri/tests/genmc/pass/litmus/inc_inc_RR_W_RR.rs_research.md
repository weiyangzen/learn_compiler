# Research: sources/rust/src/tools/miri/tests/genmc/pass/litmus/inc_inc_RR_W_RR.rs

## Purpose

GenMC litmus test inc_inc_RR_W_RR.rs. It exercises Miri-GenMC exploration of weak-memory executions for this litmus pattern and records the outcomes that should remain allowed for a passing run.

## Important APIs/Data Structures

- Shared/static state: `X`: `AtomicU64`; `A`: `u64`; `B`: `u64`; `C`: `u64`; `D`: `u64`.
- Important local functions: `miri_start`, `thread_1`, `thread_2`, `thread_3`, `thread_4`, `thread_5`.
- C ABI/exported functions involved: `miri_start`.
- Atomic operations used: `load`, `store`, `fetch_add`; orderings present: `Relaxed`.

## Control Flow

- Entry is `miri_start`, exported with `#[unsafe(no_mangle)]` for the Miri harness rather than using normal Rust `main`.
- It uses `spawn_pthreads_no_params` with standalone thread functions, making thread order explicit for the litmus scenario.
- Rust declares C ABI functions, builds Rust-side arguments, calls them in unsafe blocks, and validates the post-call values or diagnostics.
- Local functions visible in this file: `miri_start`, `thread_1`, `thread_2`, `thread_3`, `thread_4`, `thread_5`.

## Dependencies

- Depends on the local Miri GenMC test utility module for pthread spawning, joining, stderr helpers, and assumptions.
- Rust imports include `use std::ffi::c_void`, `use std::sync::atomic::AtomicU64`, `use std::sync::atomic::Ordering::*`, `use crate::genmc::*`.

## Integration Points

- Integrated into the Miri GenMC compiletest suite; revisions and stderr normalization compare explored executions and verification summaries.
- The file is intentionally small and self-contained so the model checker can enumerate all relevant interleavings.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Uses `static mut` shared state; correctness depends on the modeled synchronization and the test harness controlling interleavings.
- Memory-order changes can silently alter the set of allowed executions, so any edit must be checked against the intended litmus outcome.

## Test/Build Signals

- Adjacent expected stderr file exists at `sources/rust/src/tools/miri/tests/genmc/pass/litmus/inc_inc_RR_W_RR.stderr`.
- Revision/output baselines include `sources/rust/src/tools/miri/tests/genmc/pass/litmus/inc_inc_RR_W_RR.stderr`.
- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
- In-file validation points include `std::process::abort();`.
