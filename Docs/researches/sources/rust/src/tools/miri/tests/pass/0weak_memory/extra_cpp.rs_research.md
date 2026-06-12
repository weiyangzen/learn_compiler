# Research: sources/rust/src/tools/miri/tests/pass/0weak_memory/extra_cpp.rs

## Purpose
Covers C++-style weak-memory edge cases around atomic subobject access, mutable references, replacement, and splitting `AtomicU32` into `AtomicU16` pieces.

## Important APIs/Data Structures
- Entry points and helpers: `static_atomic_mut`, `split_u32`, `mem_replace`, `assign_to_mut`, `get_mut_write`, `from_mut_split`, `main`.
- Local data structures: no substantial custom types; the test primarily uses standard, libc, or crate-provided types.
- Important called APIs: `std/core::mem::replace`, `std/core::mem::transmute::`, `std/core::sync::atomic::`, `std/core::sync::atomic::Ordering::`, `std/core::thread::spawn`.

## Control Flow
`main` drives the scenario by invoking `get_mut_write`, `from_mut_split`, `assign_to_mut`, `mem_replace`. Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result. It also creates additional threads or tasks, so synchronization/wakeup order is part of the tested behavior. Atomic operations are intentionally sequenced to expose ordering guarantees rather than only final values.

## Dependencies
- Test directives: `//@compile-flags: -Zmiri-ignore-leaks`.
- Source dependencies include imports `std::sync::atomic::Ordering::*`, `std::sync::atomic::{AtomicU16, AtomicU32}`, `std::thread::spawn`.

## Integration Points
- This is a Miri weak-memory pass test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.
- It integrates with Miri weak-memory exploration and uses atomics/fences as the behavioral contract.

## Risks
- The source intentionally touches aliasing and atomic layout boundaries; model changes can expose UB or alter expected synchronization.
- The source uses `unsafe` blocks or FFI pointers, so pointer validity, initialization, and cleanup are part of the tested contract.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
- Build/target signal: the harness must honor the listed ignore/only/revision/compile flags exactly, because many expectations are platform- or configuration-specific.
- Concurrency/async signal: scheduling, wakeups, or atomic ordering are observable parts of the test outcome.
