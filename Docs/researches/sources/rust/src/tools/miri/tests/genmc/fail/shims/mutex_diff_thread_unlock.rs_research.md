# Research: sources/rust/src/tools/miri/tests/genmc/fail/shims/mutex_diff_thread_unlock.rs

## Purpose
This failing test exercises Miri GenMC concurrency checking for atomics, weak memory executions, data races, shims, and loom-style interleavings. Source comments describe: Test that GenMC throws an error if a `std::sync::Mutex` is unlocked from a different thread than the one that locked it.; This test will cause an error on all targets, even mutexes on that targets allow for unlocking on a different thread.. The file is a failing regression case named `mutex-diff-thread-unlock`, so its observable signal is whether Miri accepts or rejects that scenario under the harness. Key exercised mechanisms include unsafe, no_mangle, thread, read, no_main, and miri_start.

## Important APIs/data structures
Declared items: `fn miri_start(_argc: isize, _argv: *const *const u8) -> isize`, `type EvilSend`, and `static/const MUTEX`. Important exercised APIs/constructs: `unsafe`, `no_mangle`, `thread`, `read`, `no_main`, and `miri_start`.

## Control flow
Execution enters `miri_start`, and `#![no_main]` custom entry and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `Mutex::new`, `derive`, `miri_start`, `lock`, `unwrap`, `std::thread::spawn`, `drop`, and `join`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture.

## Dependencies
Imports/modules: `use std::sync::Mutex`. Crate/item attributes include `no_main`, `derive(Copy, Clone)`, and `unsafe(no_mangle)`. Semantic dependencies include `unsafe`, `no_mangle`, `thread`, `read`, `no_main`, and `miri_start`.

## Integration points
Miri GenMC test runner and its concurrent execution exploration.

## Risks
GenMC explores concurrent executions; failures can depend on memory ordering, scheduler exploration bounds, and shim modeling for synchronization primitives. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
