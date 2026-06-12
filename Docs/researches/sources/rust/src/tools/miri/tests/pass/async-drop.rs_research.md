# Research: sources/rust/src/tools/miri/tests/pass/async-drop.rs

## Purpose
Exercises the unstable async drop machinery with manually polled futures, sync-vs-async drop ordering, idempotency, references, structs, and enums.

## Important APIs/Data Structures
- Entry points and helpers: `test_async_drop`, `test_idempotency`, `main`.
- Local data structures: `AsyncInt`, `SyncInt`, `SyncThenAsync`, `AsyncReference`, `Int`, `AsyncStruct`, `AsyncEnum`.
- Important called APIs: `std/core::future::`, `std/core::future::poll_fn`, `std/core::future::ready`, `std/core::hint::black_box`, `std/core::mem::`, `std/core::pin::`, `std/core::task::`.

## Control Flow
`main` drives the scenario by invoking `noop`, `from_waker`, `test_async_drop`, `Int`, `AsyncInt`, `new`, `black_box`, `A`, `B`, `SyncInt`, `async_drop_in_place`, `as_mut_ptr`, `test_idempotency`, `ready`, `poll`, `Ready`. Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result.

## Dependencies
- Test directives: `//@revisions: stack tree tree_implicit_writes`; `//@[tree_implicit_writes]compile-flags: -Zmiri-tree-borrows -Zmiri-tree-borrows-implicit-writes`; `//@compile-flags: -Zmiri-strict-provenance`; `//@[tree]compile-flags: -Zmiri-tree-borrows`.
- Source dependencies include imports `core::future::{AsyncDrop, Future, async_drop_in_place}`, `core::hint::black_box`, `core::mem::{self, ManuallyDrop}`, `core::pin::{Pin, pin}`, `core::task::{Context, Poll, Waker}`.

## Integration Points
- This is a Miri pass regression test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.
- It is also tied to stacked-borrows/tree-borrows revision coverage.

## Risks
- This is highly sensitive to async-drop lowering, pinning, strict provenance, and borrow-model revisions.
- The source uses `unsafe` blocks or FFI pointers, so pointer validity, initialization, and cleanup are part of the tested contract.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
- Build/target signal: the harness must honor the listed ignore/only/revision/compile flags exactly, because many expectations are platform- or configuration-specific.
