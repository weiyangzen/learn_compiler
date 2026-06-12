# Research: sources/rust/src/tools/miri/tests/pass/0weak_memory/consistency.rs

## Purpose
Runs weak-memory consistency litmus tests for correlation, write-read causality, message passing, acquire/release load buffering, mixed access, and RMW/fence synchronization.

## Important APIs/Data Structures
- Entry points and helpers: `static_atomic`, `static_atomic_bool`, `spin_until_i32`, `spin_until_bool`, `test_corr`, `test_wrc`, `test_message_passing`, `test_load_buffering_acq_rel`, `test_mixed_access`, `test_single_thread`, `test_sync_through_rmw_and_fences`, `main`.
- Local data structures: `EvilSend`.
- Important called APIs: `std/core::hint::spin_loop`, `std/core::sync::atomic::`, `std/core::sync::atomic::Ordering::`, `std/core::thread::spawn`.

## Control Flow
`main` drives the scenario by invoking `test_single_thread`, `test_mixed_access`, `test_load_buffering_acq_rel`, `test_message_passing`, `test_wrc`, `test_corr`, `test_sync_through_rmw_and_fences`. Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result. It also creates additional threads or tasks, so synchronization/wakeup order is part of the tested behavior. Atomic operations are intentionally sequenced to expose ordering guarantees rather than only final values.

## Dependencies
- Test directives: `//@compile-flags: -Zmiri-ignore-leaks -Zmiri-disable-stacked-borrows -Zmiri-disable-validation`; `//@compile-flags: -Zmiri-provenance-gc=10000`.
- Source dependencies include imports `std::sync::atomic::Ordering::*`, `std::sync::atomic::{AtomicBool, AtomicI32, Ordering, fence}`, `std::thread::spawn`.

## Integration Points
- This is a Miri weak-memory pass test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.
- It integrates with Miri weak-memory exploration and uses atomics/fences as the behavioral contract.
- It is also tied to stacked-borrows/tree-borrows revision coverage.

## Risks
- The tests intentionally disable some Miri checks and spin on atomics; regressions are usually memory-model ordering mistakes or schedule exploration changes.
- The source uses `unsafe` blocks or FFI pointers, so pointer validity, initialization, and cleanup are part of the tested contract.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
- Build/target signal: the harness must honor the listed ignore/only/revision/compile flags exactly, because many expectations are platform- or configuration-specific.
- Concurrency/async signal: scheduling, wakeups, or atomic ordering are observable parts of the test outcome.
