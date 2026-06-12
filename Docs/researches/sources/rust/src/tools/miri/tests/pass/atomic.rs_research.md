# Research: sources/rust/src/tools/miri/tests/pass/atomic.rs

## Purpose
Broad atomic API coverage for bools, integer operations, u64 support, fences, pointers, and weak compare-exchange behavior across borrow models.

## Important APIs/Data Structures
- Entry points and helpers: `main`, `atomic_bool`, `atomic_all_ops`, `atomic_u64`, `atomic_fences`, `atomic_ptr`, `weak_sometimes_fails`.
- Local data structures: no substantial custom types; the test primarily uses standard, libc, or crate-provided types.
- Important called APIs: `std/core::ptr`, `std/core::sync::atomic::`, `std/core::sync::atomic::AtomicU64`, `std/core::sync::atomic::Ordering::`.

## Control Flow
`main` drives the scenario by invoking `atomic_bool`, `atomic_all_ops`, `atomic_fences`, `atomic_ptr`, `weak_sometimes_fails`, `atomic_u64`. Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result. Atomic operations are intentionally sequenced to expose ordering guarantees rather than only final values.

## Dependencies
- Test directives: `//@revisions: stack tree tree_implicit_writes`; `//@[tree_implicit_writes]compile-flags: -Zmiri-tree-borrows -Zmiri-tree-borrows-implicit-writes`; `//@[tree]compile-flags: -Zmiri-tree-borrows`; `//@compile-flags: -Zmiri-strict-provenance`.
- Source dependencies include imports `std::sync::atomic::Ordering::*`, `std::sync::atomic::{AtomicBool, AtomicIsize, AtomicPtr, AtomicUsize, compiler_fence, fence}`.

## Integration Points
- This is a Miri pass regression test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.
- It is also tied to stacked-borrows/tree-borrows revision coverage.

## Risks
- The risks are ordering semantics, strict provenance for atomic pointers, and tree-borrows interaction with atomic mutation.
- The source uses `unsafe` blocks or FFI pointers, so pointer validity, initialization, and cleanup are part of the tested contract.
- Platform cfgs and harness target filters are significant; running this outside its intended target can make failures meaningless.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
- Build/target signal: the harness must honor the listed ignore/only/revision/compile flags exactly, because many expectations are platform- or configuration-specific.
- Concurrency/async signal: scheduling, wakeups, or atomic ordering are observable parts of the test outcome.
