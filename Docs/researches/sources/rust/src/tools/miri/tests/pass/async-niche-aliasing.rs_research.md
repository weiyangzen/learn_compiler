# Research: sources/rust/src/tools/miri/tests/pass/async-niche-aliasing.rs

## Purpose
Checks niche optimization and aliasing around futures, custom wakers, `MaybeDone`, and tree-borrows revisions.

## Important APIs/Data Structures
- Entry points and helpers: `main`.
- Local data structures: `ThingAdder`, `DummyWaker`, `MaybeDone`.
- Important called APIs: `std/core::future::Future`, `std/core::mem::MaybeUninit`, `std/core::pin::Pin`, `std/core::sync::Arc`, `std/core::task::`.

## Control Flow
`main` drives the scenario by invoking `to_owned`, `has`, `String`, `new`, `Future`, `new_unchecked`, `into`, `from_waker`, `as_mut`, `poll`. Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result.

## Dependencies
- Test directives: `//@revisions: stack tree tree_implicit_writes`; `//@[tree_implicit_writes]compile-flags: -Zmiri-tree-borrows -Zmiri-tree-borrows-implicit-writes`; `//@[tree]compile-flags: -Zmiri-tree-borrows`.
- Source dependencies include imports `std::future::Future`, `std::mem::MaybeUninit`, `std::pin::Pin`, `std::sync::Arc`, `std::task::{Context, Poll, Wake}`.

## Integration Points
- This is a Miri pass regression test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.
- It is also tied to stacked-borrows/tree-borrows revision coverage.

## Risks
- The important risk is that future layout niches must not create invalid aliasing or stale references during polling.
- The source uses `unsafe` blocks or FFI pointers, so pointer validity, initialization, and cleanup are part of the tested contract.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
- Build/target signal: the harness must honor the listed ignore/only/revision/compile flags exactly, because many expectations are platform- or configuration-specific.
