# Research: sources/rust/src/tools/miri/tests/genmc/fail/atomics/atomic_ptr_invalid_provenance.rs

## Purpose
This failing test exercises Miri GenMC concurrency checking for atomics, weak memory executions, data races, shims, and loom-style interleavings. Source comments describe: Test that we can distinguish two pointers with the same address, but different provenance, after they are sent to GenMC and back.; We have two variants, one where we send such a pointer to GenMC, and one where we make it on the GenMC side.. The expected diagnostic centers on points to before the beginning of the allocation. Key exercised mechanisms include unsafe, no_mangle, Atomic, Ordering, abort, and ptr.

## Important APIs/data structures
Declared items: `fn miri_start(_argc: isize, _argv: *const *const u8) -> isize`. Important exercised APIs/constructs: `unsafe`, `no_mangle`, `Atomic`, `Ordering`, `abort`, `ptr`, `Box`, `no_main`, `miri_start`, `store`, `load`, and `fetch_byte_add`.

## Control flow
Execution enters `miri_start`, and `#![no_main]` custom entry and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `miri_start`, `AtomicPtr::new`, `std::ptr::null_mut`, `Box::new`, `Box::as_mut_ptr`, `store`, `load`, and `std::process::abort`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::sync::atomic::AtomicPtr`, and `use std::sync::atomic::Ordering::*`. Crate/item attributes include `no_main`, `feature(box_as_ptr)`, and `unsafe(no_mangle)`. Semantic dependencies include `unsafe`, `no_mangle`, `Atomic`, `Ordering`, `abort`, `ptr`, `Box`, and `no_main`.

## Integration points
Miri GenMC test runner and its concurrent execution exploration, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
GenMC explores concurrent executions; failures can depend on memory ordering, scheduler exploration bounds, and shim modeling for synchronization primitives. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: points to before the beginning of the allocation`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
