# Research: sources/rust/src/tools/miri/tests/genmc/pass/std/arc.rs

## Purpose

Miri-GenMC standard-library smoke test for arc.rs. It validates that the selected std API can run under GenMC scheduling and synchronization constraints.

## Important APIs/Data Structures

- Important local functions: `main`.
- Uses `Arc` and/or `Weak` reference-counting APIs across threads.

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- It spawns Rust threads and uses joins, yields, or deliberate non-joins to exercise scheduling and cleanup behavior.
- Local functions visible in this file: `main`.

## Dependencies

- Rust imports include `use std::sync::Arc`.

## Integration Points

- Integrated into the Miri GenMC compiletest suite; revisions and stderr normalization compare explored executions and verification summaries.
- The file is intentionally small and self-contained so the model checker can enumerate all relevant interleavings.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- Risk is primarily semantic drift: small edits can change what the test proves even when it still compiles.

## Test/Build Signals

- Compiletest directives: `//@revisions: check_count try_upgrade`.
- Revision/output baselines include `sources/rust/src/tools/miri/tests/genmc/pass/std/arc.check_count.stderr`, `sources/rust/src/tools/miri/tests/genmc/pass/std/arc.try_upgrade.stderr`.
- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
- In-file validation points include `assert!(*data_clone == 42);`; `assert_eq!(*strong, 42);`; `assert!(weak.upgrade().is_none());`.
