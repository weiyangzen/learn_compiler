# Research: sources/rust/src/tools/miri/tests/pass/0weak_memory/weak.rs

## Purpose
Checks weak-memory outcome exploration for relaxed and seq-cst examples, initialization writes, fetch-add replacement, and release-sequence variants.

## Important APIs/Data Structures
- Entry points and helpers: `static_atomic`, `spin_until`, `relaxed`, `seq_cst`, `initialization_write`, `faa_replaced_by_load`, `weaker_release_sequences`, `release_sequence`, `old_release_store`, `main`.
- Local data structures: `EvilSend`.
- Important called APIs: `std/core::hint::spin_loop`, `std/core::ptr::from_ref`, `std/core::sync::atomic::`, `std/core::sync::atomic::Ordering::`, `std/core::thread::spawn`.

## Control Flow
`main` drives the scenario by invoking `relaxed`, `seq_cst`, `initialization_write`, `faa_replaced_by_load`, `release_sequence`, `weaker_release_sequences`, `old_release_store`. Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result. It also creates additional threads or tasks, so synchronization/wakeup order is part of the tested behavior. Atomic operations are intentionally sequenced to expose ordering guarantees rather than only final values.

## Dependencies
- Test directives: `//@compile-flags: -Zmiri-ignore-leaks -Zmiri-fixed-schedule`; `//@compile-flags: -Zmiri-provenance-gc=10000`.
- Source dependencies include local modules `utils`; imports `std::sync::atomic::Ordering::*`, `std::sync::atomic::{AtomicUsize, fence}`, `std::thread::spawn`, `utils::check_all_outcomes`.

## Integration Points
- This is a Miri weak-memory pass test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.
- It integrates with Miri weak-memory exploration and uses atomics/fences as the behavioral contract.

## Risks
- The file uses fixed scheduling plus `check_all_outcomes`; the main risk is missing or extra observable outcomes after memory-model changes.
- The source uses `unsafe` blocks or FFI pointers, so pointer validity, initialization, and cleanup are part of the tested contract.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
- Build/target signal: the harness must honor the listed ignore/only/revision/compile flags exactly, because many expectations are platform- or configuration-specific.
- Concurrency/async signal: scheduling, wakeups, or atomic ordering are observable parts of the test outcome.
