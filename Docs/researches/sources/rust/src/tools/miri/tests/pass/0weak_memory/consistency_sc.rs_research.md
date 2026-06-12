# Research: sources/rust/src/tools/miri/tests/pass/0weak_memory/consistency_sc.rs

## Purpose
Focuses on sequentially-consistent atomics and fences, including store buffering, IRIW, C++20 fence fixes, release/acquire fence access, and SC-vs-relaxed interactions.

## Important APIs/Data Structures
- Entry points and helpers: `static_atomic`, `static_atomic_bool`, `spin_until_i32`, `spin_until_bool`, `test_sc_store_buffering`, `test_iriw_sc_rlx`, `test_cpp20_sc_fence_fix`, `test_cpp20_rwc_syncs`, `test_sc_fence_release`, `test_sc_fence_access`, `test_sc_fence_access_relacq`, `test_sc_multi_fence`, `test_sc_relaxed`, `main`.
- Local data structures: no substantial custom types; the test primarily uses standard, libc, or crate-provided types.
- Important called APIs: `std/core::hint::spin_loop`, `std/core::sync::atomic::`, `std/core::sync::atomic::Ordering::`, `std/core::thread::spawn`.

## Control Flow
`main` drives the scenario by invoking `test_sc_store_buffering`, `test_iriw_sc_rlx`, `test_cpp20_sc_fence_fix`, `test_cpp20_rwc_syncs`, `test_sc_fence_release`, `test_sc_fence_access`, `test_sc_fence_access_relacq`, `test_sc_multi_fence`, `test_sc_relaxed`. Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result. It also creates additional threads or tasks, so synchronization/wakeup order is part of the tested behavior. Atomic operations are intentionally sequenced to expose ordering guarantees rather than only final values.

## Dependencies
- Test directives: `//@compile-flags: -Zmiri-ignore-leaks -Zmiri-disable-stacked-borrows -Zmiri-disable-validation`; `//@compile-flags: -Zmiri-provenance-gc=10000`.
- Source dependencies include imports `std::sync::atomic::Ordering::*`, `std::sync::atomic::{AtomicBool, AtomicI32, Ordering, fence}`, `std::thread::spawn`.

## Integration Points
- This is a Miri weak-memory pass test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.
- It integrates with Miri weak-memory exploration and uses atomics/fences as the behavioral contract.
- It is also tied to stacked-borrows/tree-borrows revision coverage.

## Risks
- The subtle risk is incorrectly modeling the global SC order and its synchronization with relaxed operations and fences.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
- Build/target signal: the harness must honor the listed ignore/only/revision/compile flags exactly, because many expectations are platform- or configuration-specific.
- Concurrency/async signal: scheduling, wakeups, or atomic ordering are observable parts of the test outcome.
