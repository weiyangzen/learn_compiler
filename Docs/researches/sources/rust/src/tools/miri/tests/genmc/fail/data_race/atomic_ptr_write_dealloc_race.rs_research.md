# Research: sources/rust/src/tools/miri/tests/genmc/fail/data_race/atomic_ptr_write_dealloc_race.rs

## Purpose
This failing test exercises Miri GenMC concurrency checking for atomics, weak memory executions, data races, shims, and loom-style interleavings. Source comments describe: Test that use-after-free bugs involving atomic pointers are detected in GenMC mode.; Compared to `atomic_ptr_dealloc_write_race.rs`, this variant checks that the data race is still detected, even if the write happens before the free.. The expected diagnostic centers on Undefined Behavior. Key exercised mechanisms include unsafe, no_mangle, Atomic, Ordering, thread, and ptr.

## Important APIs/data structures
Declared items: `fn miri_start(_argc: isize, _argv: *const *const u8) -> isize`, `static/const X`, and `static/const Y`. Important exercised APIs/constructs: `unsafe`, `no_mangle`, `Atomic`, `Ordering`, `thread`, `ptr`, `read`, `write`, `no_main`, `miri_start`, `genmc`, and `load`.

## Control flow
Execution enters `miri_start`, and `#![no_main]` custom entry and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `error`, `events`, `AtomicPtr::new`, `std::ptr::null_mut`, `miri_start`, `spawn_pthread_closure`, `load`, and `miri_genmc_assume`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::sync::atomic::AtomicPtr`, `use std::sync::atomic::Ordering::*`, `use crate::genmc::*`, `use crate::utils::*`, `path module genmc from ../../../utils/genmc.rs`, `path module utils from ../../../utils/mod.rs`, `mod genmc`, and `mod utils`. Crate/item attributes include `no_main`, `path = "../../../utils/genmc.rs"`, `path = "../../../utils/mod.rs"`, and `unsafe(no_mangle)`. Semantic dependencies include `unsafe`, `no_mangle`, `Atomic`, `Ordering`, `thread`, `ptr`, `read`, and `write`.

## Integration points
Miri GenMC test runner and its concurrent execution exploration, inline `//~ ERROR` annotations that bind source locations to diagnostics, and shared Miri test utilities imported by path.

## Risks
GenMC explores concurrent executions; failures can depend on memory ordering, scheduler exploration bounds, and shim modeling for synchronization primitives. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: Undefined Behavior`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
