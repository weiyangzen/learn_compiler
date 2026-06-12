# Research: sources/rust/src/tools/miri/tests/pass/track-caller-attribute.rs

## Purpose
This pass test thoroughly validates `#[track_caller]` through direct calls, function pointers, trait objects, closures, macros, and coroutines.

## Important APIs/data structures
Important APIs include `Location::caller`, `core::intrinsics`, tracked functions, traits `Tracked`/implementors, closure invocation helpers, and `Coroutine`/`Pin`. File-local definitions include `tracked`, `nested_intrinsic`, `nested_tracked`, `caller_location_from_macro`, `test_basic`, `test_fn_ptr`, `pass_to_ptr_call`, `tracked_unit`, `test_trait_obj`, `Tracked`, `handle`, `TRACKED`, `test_trait_obj2`, `Foo`, `foo`, `Bar`, `test_closure`, `mono_invoke_fn`, and others.

## Control flow
Control flow starts at `main`, then calls or exercises `tracked`, `nested_intrinsic`, `nested_tracked`, `caller_location_from_macro`, `test_basic`, `test_fn_ptr`, `pass_to_ptr_call`, `tracked_unit`, `test_trait_obj`, `Tracked`, `handle`, `TRACKED`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
Direct dependencies include `use std::ops::{Coroutine, CoroutineState};`, `use std::panic::Location;`, `use std::pin::Pin;`.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: the main risk is weakening assertions so the file still runs but no longer guards the original regression.

## Test/build signals
Build/test signals are embedded in the test header: `#![feature(core_intrinsics)]`, `#![feature(stmt_expr_attributes)]`, `#![feature(closure_track_caller)]`, `#![feature(coroutine_trait)]`, `#![feature(coroutines)]`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
