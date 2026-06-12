# Research: sources/rust/library/panic_unwind/src/dummy.rs

## Purpose

`dummy.rs` is the fallback unwinding backend for targets that do not support unwinding. It provides the required backend interface but aborts for both panic start and cleanup.

## Important APIs and Data Structures

- `cleanup(_ptr: *mut u8) -> Box<dyn Any + Send>` matches the backend cleanup signature.
- `panic(_data: Box<dyn Any + Send>) -> u32` matches the backend panic-start signature.
- Both functions call `core::intrinsics::abort()`.

## Control Flow

Both entry points ignore their inputs and immediately abort. There is no attempt to inspect payload data, raise an exception, or recover a panic object.

## Dependencies

The file depends on `alloc::boxed::Box`, `core::any::Any`, and `core::intrinsics`.

## Integration Points

`panic_unwind::src/lib.rs` selects this module for unsupported unwinding targets such as bare-metal, UEFI, ESP-IDF, CUDA NVPTX, AVR, L4Re, and other fallback cases. It satisfies the common `imp::{panic, cleanup}` interface.

## Risks

Any target routed here loses unwind semantics despite using the `panic_unwind` crate interface. Calling cleanup on such a target is terminal. Target cfg mistakes can silently turn expected unwinding into aborting behavior.

## Test and Build Signals

Unsupported-target builds should compile successfully and abort on panic. Tests expecting `catch_unwind` recovery should not be run against this backend unless they explicitly expect abort behavior.
