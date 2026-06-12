# Research: sources/rust/src/tools/miri/tests/genmc/pass/atomics/cas_failure_ord_racy_key_init.rs

## Purpose
This passing test exercises Miri GenMC concurrency checking for atomics, weak memory executions, data races, shims, and loom-style interleavings. Source comments describe: Adapted from: `impl LazyKey`, `fn lazy_init`: rust/library/std/src/sys/thread_local/key/racy.rs; Two threads race to initialize a key, which is just an index into an array in this test.. The file is a passing regression case named `cas-failure-ord-racy-key-init`, so its observable signal is whether Miri accepts or rejects that scenario under the harness. Key exercised mechanisms include unsafe, no_mangle, Atomic, Ordering, thread, and abort.

## Important APIs/data structures
Declared items: `fn miri_start(_argc: isize, _argv: *const *const u8) -> isize`, `fn get_or_init(key: usize) -> usize`, `static/const KEY_SENTVAL`, `static/const KEY`, and `static/const VALUES`. Important exercised APIs/constructs: `unsafe`, `no_mangle`, `Atomic`, `Ordering`, `thread`, `abort`, `read`, `no_main`, `miri_start`, `genmc`, and `compare_exchange`.

## Control flow
Execution enters `miri_start`, and `#![no_main]` custom entry and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `AtomicUsize::new`, `miri_start`, `spawn_pthread_closure`, `get_or_init`, `std::process::abort`, `join_pthreads`, and `compare_exchange`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture.

## Dependencies
Imports/modules: `use std::sync::atomic::AtomicUsize`, `use std::sync::atomic::Ordering::*`, `use crate::genmc::*`, `path module genmc from ../../../utils/genmc.rs`, and `mod genmc`. Crate/item attributes include `no_main`, `path = "../../../utils/genmc.rs"`, and `unsafe(no_mangle)`. Semantic dependencies include `unsafe`, `no_mangle`, `Atomic`, `Ordering`, `thread`, `abort`, `read`, and `no_main`.

## Integration points
Miri GenMC test runner and its concurrent execution exploration, and shared Miri test utilities imported by path.

## Risks
GenMC explores concurrent executions; failures can depend on memory ordering, scheduler exploration bounds, and shim modeling for synchronization primitives. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri/GenMC should explore the test without reporting undefined behavior or aborting. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
