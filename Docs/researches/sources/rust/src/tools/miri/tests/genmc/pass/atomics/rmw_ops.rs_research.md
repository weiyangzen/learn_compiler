# Research: sources/rust/src/tools/miri/tests/genmc/pass/atomics/rmw_ops.rs

## Purpose
This passing test exercises Miri GenMC concurrency checking for atomics, weak memory executions, data races, shims, and loom-style interleavings. Source comments describe: This test check for correct handling of atomic read-modify-write operations for all integer sizes.; Atomic max and min should return the previous value, and store the result in the atomic.. The file is a passing regression case named `rmw-ops`, so its observable signal is whether Miri accepts or rejects that scenario under the harness. Key exercised mechanisms include unsafe, no_mangle, Atomic, Ordering, abort, and read.

## Important APIs/data structures
Declared items: `fn miri_start(_argc: isize, _argv: *const *const u8) -> isize`, and `static/const ORD`. Important exercised APIs/constructs: `unsafe`, `no_mangle`, `Atomic`, `Ordering`, `abort`, `read`, `write`, `no_main`, `miri_start`, `genmc`, `store`, and `fetch_max`.

## Control flow
Execution enters `miri_start`, and `#![no_main]` custom entry and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `std::process::abort`, `new`, `assert_eq`, `fetch_max`, `fetch_add`, `wrapping_add`, `load`, and `store`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture.

## Dependencies
Imports/modules: `use std::sync::atomic::*`. Crate/item attributes include `no_main`, and `unsafe(no_mangle)`. Semantic dependencies include `unsafe`, `no_mangle`, `Atomic`, `Ordering`, `abort`, `read`, `write`, and `no_main`.

## Integration points
Miri GenMC test runner and its concurrent execution exploration.

## Risks
GenMC explores concurrent executions; failures can depend on memory ordering, scheduler exploration bounds, and shim modeling for synchronization primitives. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri/GenMC should explore the test without reporting undefined behavior or aborting. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
