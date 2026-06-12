# Research: sources/rust/src/tools/miri/tests/genmc/fail/shims/exit.rs

## Purpose
This failing test exercises Miri GenMC concurrency checking for atomics, weak memory executions, data races, shims, and loom-style interleavings. Source comments describe: If we exit immediately, we might entirely miss the UB in the other thread.. The expected diagnostic centers on entering unreachable code. Key exercised mechanisms include unsafe, thread, and read.

## Important APIs/data structures
Declared items: `fn main()`. Important exercised APIs/constructs: `unsafe`, `thread`, and `read`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `std::thread::spawn`, `std::hint::unreachable_unchecked`, and `std::process::exit`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Semantic dependencies include `unsafe`, `thread`, and `read`.

## Integration points
Miri GenMC test runner and its concurrent execution exploration, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
GenMC explores concurrent executions; failures can depend on memory ordering, scheduler exploration bounds, and shim modeling for synchronization primitives. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: entering unreachable code`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
