# Research: sources/rust/src/tools/clippy/tests/ui/non_send_fields_in_send_ty.rs

## Purpose

This is a Clippy UI test for `non_send_fields_in_send_ty` (`Send` implementations for types containing fields that are not send-safe). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 12 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `non_send_fields_in_send_ty`. Functions and methods exercised: `main`. Local data types and modules: structs `RingBuffer`, `MvccRwLock`, `ArcGuard`, `DeviceHandle`, `NoGeneric`, `MultiField`, `WrappedNonNull`, `MultiParam`, `HeuristicTest`, `AttrTest1`, plus 2 more; enums `MyOption`, `AttrTest3`; traits `UsbContext`, `that`; modules none. Notable method or associated-call surface: no method-heavy API surface.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `for`, and the test relies on compiletest comparing 12 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: `use std::cell::UnsafeCell`, `use std::ptr::NonNull`, `use std::rc::Rc`, `use std::sync::{Arc, Mutex, MutexGuard}`. Compiletest directives: none. Crate-level attributes configure `warn(clippy::non_send_fields_in_send_ty)`, `feature(extern_types)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `non_send_fields_in_send_ty` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `non_send_fields_in_send_ty`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits; unsafe or ABI-sensitive snippets make semantic preservation more important than style simplification; async lowering can obscure the source shape that the lint is trying to report. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 12 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is absent. Annotation-like diagnostic comments counted: 12.
