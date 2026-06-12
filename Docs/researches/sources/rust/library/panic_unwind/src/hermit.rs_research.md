# Research: sources/rust/library/panic_unwind/src/hermit.rs

## Purpose

`hermit.rs` is the Hermit target backend for `panic_unwind`, but current unwinding support is stubbed out by aborting.

## Important APIs and Data Structures

- The external Rust ABI symbol `__rust_abort() -> !` is imported from `std::rt`.
- `cleanup(_ptr: *mut u8) -> Box<dyn Any + Send>` matches the backend cleanup interface.
- `panic(_data: Box<dyn Any + Send>) -> u32` matches the backend panic-start interface.

## Control Flow

Both `cleanup` and `panic` ignore their inputs and call `__rust_abort`, which never returns. No exception object is created, inspected, or recovered.

## Dependencies

The file depends on `alloc::boxed::Box`, `core::any::Any`, and the `std::rt` internal abort symbol.

## Integration Points

`panic_unwind::src/lib.rs` selects this backend for `target_os = "hermit"`. It allows the crate to compile for Hermit while preserving the current policy that unwinding is unsupported there.

## Risks

Hermit builds using `panic_unwind` still abort on panic. If Hermit gains real unwinding support, this file must be replaced or expanded; otherwise `catch_unwind` style expectations will remain impossible.

## Test and Build Signals

Hermit target compilation should resolve `__rust_abort`. Runtime panic tests should observe process abort rather than stack unwinding or payload recovery.
