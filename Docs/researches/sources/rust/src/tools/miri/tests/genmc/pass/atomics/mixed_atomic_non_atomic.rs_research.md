# Research: sources/rust/src/tools/miri/tests/genmc/pass/atomics/mixed_atomic_non_atomic.rs

## Purpose
This passing test exercises Miri GenMC concurrency checking for atomics, weak memory executions, data races, shims, and loom-style interleavings. Source comments describe: Test that we can read the value of a non-atomic store atomically and an of an atomic value non-atomically.; 8 byte unsigned integer:. The file is a passing regression case named `mixed-atomic-non-atomic`, so its observable signal is whether Miri accepts or rejects that scenario under the harness. Key exercised mechanisms include unsafe, no_mangle, Atomic, Ordering, abort, and ptr.

## Important APIs/data structures
Declared items: `fn miri_start(_argc: isize, _argv: *const *const u8) -> isize`, `static/const X`, and `static/const Y`. Important exercised APIs/constructs: `unsafe`, `no_mangle`, `Atomic`, `Ordering`, `abort`, `ptr`, `read`, `no_main`, `miri_start`, `store`, and `load`.

## Control flow
Execution enters `miri_start`, and `#![no_main]` custom entry and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `AtomicU64::new`, `AtomicI8::new`, `std::process::abort`, `miri_start`, `assert_equals`, `load`, `store`, and `as_ptr`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture.

## Dependencies
Imports/modules: `use std::sync::atomic::Ordering::*`, and `use std::sync::atomic::{AtomicI8, AtomicU64}`. Crate/item attributes include `no_main`, and `unsafe(no_mangle)`. Semantic dependencies include `unsafe`, `no_mangle`, `Atomic`, `Ordering`, `abort`, `ptr`, `read`, and `no_main`.

## Integration points
Miri GenMC test runner and its concurrent execution exploration.

## Risks
GenMC explores concurrent executions; failures can depend on memory ordering, scheduler exploration bounds, and shim modeling for synchronization primitives. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri/GenMC should explore the test without reporting undefined behavior or aborting. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
