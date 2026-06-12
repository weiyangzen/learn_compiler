# Research: sources/rust-clippy/tests/ui/non_send_fields_in_send_ty.rs

## Purpose

`sources/rust-clippy/tests/ui/non_send_fields_in_send_ty.rs` is a Rust Clippy UI test for manual `Send` implementations whose fields are not Send. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `non_send_fields_in_send_ty` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: manual `Send` implementations whose fields are not Send; focus area: unsafe impls, field types, raw pointers, and generic bounds.
- Lint configuration references: `clippy::non_send_fields_in_send_ty, clippy::some`.
- Local declarations: fn items: main; struct items: RingBuffer, MvccRwLock, ArcGuard, DeviceHandle, NoGeneric, MultiField, WrappedNonNull, MultiParam, HeuristicTest, AttrTest1 and 2 more; enum items: MyOption, AttrTest3; trait items: UsbContext, that; static/const items: T, N.
- Special coverage signals: nightly feature gates, unsafe-code coverage.

## Control Flow

`main` drives the primary diagnostic matrix; for-loops exercise iterator/range behavior. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real non send fields in send ty cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

standard/core imports: use std::cell::UnsafeCell, use std::ptr::NonNull, use std::rc::Rc, use std::sync::{Arc, Mutex, MutexGuard}.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint.

## Risks

diagnostic spans must stay aligned with the `//~` anchors unsafe blocks and raw operations should not be rewritten past semantic boundaries

## Test and Build Signals

Success signal: compiling this 145-line UI fixture under Clippy emits the expected `non_send_fields_in_send_ty`-related diagnostics at 12 inline marker(s). Allow attributes (3) suppress neighboring lints so this file remains focused on its target behavior. Additional build signals come from nightly feature gates, unsafe-code coverage.
