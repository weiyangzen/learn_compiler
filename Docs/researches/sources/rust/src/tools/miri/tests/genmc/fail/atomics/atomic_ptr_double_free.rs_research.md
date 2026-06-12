# Research: sources/rust/src/tools/miri/tests/genmc/fail/atomics/atomic_ptr_double_free.rs

## Purpose
This failing test exercises Miri GenMC concurrency checking for atomics, weak memory executions, data races, shims, and loom-style interleavings. Source comments describe: Test that we can detect a double-free bug across two threads, which only shows up if the second thread reads an atomic pointer at a very specific moment.; GenMC can detect this error consistently, without having to run the buggy code with multiple RNG seeds or in a loop.. The expected diagnostic centers on Undefined Behavior. Key exercised mechanisms include unsafe, no_mangle, Atomic, Ordering, thread, and ptr.

## Important APIs/data structures
Declared items: `fn free(ptr: *mut u64)`, `fn miri_start(_argc: isize, _argv: *const *const u8) -> isize`, and `static/const X`. Important exercised APIs/constructs: `unsafe`, `no_mangle`, `Atomic`, `Ordering`, `thread`, `ptr`, `read`, `repr`, `no_main`, `miri_start`, `genmc`, and `store`.

## Control flow
Execution enters `miri_start`, and `#![no_main]` custom entry and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `AtomicPtr::new`, `std::ptr::null_mut`, `free`, `dealloc`, `miri_start`, `spawn_pthread_closure`, `alloc`, and `store`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::alloc::{Layout, alloc, dealloc}`, `use std::sync::atomic::AtomicPtr`, `use std::sync::atomic::Ordering::*`, `use crate::genmc::*`, `path module genmc from ../../../utils/genmc.rs`, and `mod genmc`. Crate/item attributes include `no_main`, `path = "../../../utils/genmc.rs"`, and `unsafe(no_mangle)`. Semantic dependencies include `unsafe`, `no_mangle`, `Atomic`, `Ordering`, `thread`, `ptr`, `read`, and `repr`.

## Integration points
Miri GenMC test runner and its concurrent execution exploration, inline `//~ ERROR` annotations that bind source locations to diagnostics, and shared Miri test utilities imported by path.

## Risks
GenMC explores concurrent executions; failures can depend on memory ordering, scheduler exploration bounds, and shim modeling for synchronization primitives. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: Undefined Behavior`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
