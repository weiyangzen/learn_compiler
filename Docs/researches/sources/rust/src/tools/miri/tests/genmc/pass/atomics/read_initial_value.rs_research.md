# Research: sources/rust/src/tools/miri/tests/genmc/pass/atomics/read_initial_value.rs

## Purpose
This passing test exercises Miri GenMC concurrency checking for atomics, weak memory executions, data races, shims, and loom-style interleavings. Source comments describe: Test that we can read the initial value of global, heap and stack allocations in GenMC mode.; Read initial value of global allocation.. The file is a passing regression case named `read-initial-value`, so its observable signal is whether Miri accepts or rejects that scenario under the harness. Key exercised mechanisms include unsafe, no_mangle, Atomic, Ordering, abort, and ptr.

## Important APIs/data structures
Declared items: `fn miri_start(_argc: isize, _argv: *const *const u8) -> isize`, and `static/const X`. Important exercised APIs/constructs: `unsafe`, `no_mangle`, `Atomic`, `Ordering`, `abort`, `ptr`, `read`, `Box`, `no_main`, `miri_start`, and `load`.

## Control flow
Execution enters `miri_start`, and `#![no_main]` custom entry and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `AtomicU64::new`, `miri_start`, `as_ptr`, `std::process::abort`, `load`, and `Box::new`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture.

## Dependencies
Imports/modules: `use std::sync::atomic::AtomicU64`, and `use std::sync::atomic::Ordering::*`. Crate/item attributes include `no_main`, and `unsafe(no_mangle)`. Semantic dependencies include `unsafe`, `no_mangle`, `Atomic`, `Ordering`, `abort`, `ptr`, `read`, and `Box`.

## Integration points
Miri GenMC test runner and its concurrent execution exploration.

## Risks
GenMC explores concurrent executions; failures can depend on memory ordering, scheduler exploration bounds, and shim modeling for synchronization primitives. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri/GenMC should explore the test without reporting undefined behavior or aborting. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
