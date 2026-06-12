# Research: sources/rust/src/tools/miri/tests/genmc/fail/data_race/weak_orderings.rs

## Purpose
This failing test exercises Miri GenMC concurrency checking for atomics, weak memory executions, data races, shims, and loom-style interleavings. Source comments describe: Translated from GenMC's test `wrong/racy/MP+rel+rlx`, `MP+rlx+acq` and `MP+rlx+rlx`.; Test if Miri with GenMC can detect the data race on `X`.. The expected diagnostic centers on Undefined Behavior: Non-atomic race. Key exercised mechanisms include unsafe, no_mangle, Atomic, Ordering, thread, and read.

## Important APIs/data structures
Declared items: `fn miri_start(_argc: isize, _argv: *const *const u8) -> isize`, `static/const X`, `static/const Y`, `static/const STORE_ORD`, and `static/const LOAD_ORD`. Important exercised APIs/constructs: `unsafe`, `no_mangle`, `Atomic`, `Ordering`, `thread`, `read`, `write`, `no_main`, `miri_start`, `genmc`, `store`, and `load`.

## Control flow
Execution enters `miri_start`, and `#![no_main]` custom entry and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `AtomicUsize::new`, `miri_start`, `spawn_pthread_closure`, `store`, and `load`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::sync::atomic::AtomicUsize`, `use std::sync::atomic::Ordering::{self, *}`, `use genmc::spawn_pthread_closure`, `path module genmc from ../../../utils/genmc.rs`, and `mod genmc`. Crate/item attributes include `no_main`, `path = "../../../utils/genmc.rs"`, and `unsafe(no_mangle)`. Semantic dependencies include `unsafe`, `no_mangle`, `Atomic`, `Ordering`, `thread`, `read`, `write`, and `no_main`.

## Integration points
Miri GenMC test runner and its concurrent execution exploration, inline `//~ ERROR` annotations that bind source locations to diagnostics, and shared Miri test utilities imported by path.

## Risks
GenMC explores concurrent executions; failures can depend on memory ordering, scheduler exploration bounds, and shim modeling for synchronization primitives. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: Undefined Behavior: Non-atomic race`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
