# Research: sources/rust/library/std/tests/panic.rs

## Purpose
This file verifies which standard types implement the panic-safety marker trait `UnwindSafe`.

## Important APIs/Data Structures
The helper `assert<T: UnwindSafe + ?Sized>()` is a compile-time trait assertion. The test covers scalars, references, raw pointers, `str`, a local `Foo`, `Vec`, `String`, `RefCell`, `Box`, `Mutex`, `RwLock`, `Rc`, `Arc`, boxed slices, boxed trait objects, and `AssertUnwindSafe`.

## Control Flow
The only runtime test calls the generic assertion for many types. Nested generic functions `bar<T>` and `baz<T: UnwindSafe>` assert conditional implementations for lock types and container wrappers.

## Dependencies
It depends on `std::panic::{AssertUnwindSafe, UnwindSafe}`, `std::cell::RefCell`, `std::rc::Rc`, and `std::sync::{Arc, Mutex, RwLock}`.

## Integration Points
This is primarily a trait-implementation contract test between std marker traits and common standard containers/synchronization types.

## Risks
Because the assertions are compile-time, a regression appears as a build failure rather than a runtime failure. The test is broad but only covers positive implementations, not types expected to be `!UnwindSafe`.

## Test/Build Signals
Successful compilation is the main signal. The runtime test has no dynamic assertions beyond reaching the end.
