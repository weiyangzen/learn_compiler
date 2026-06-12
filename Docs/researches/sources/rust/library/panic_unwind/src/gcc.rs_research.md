# Research: sources/rust/library/panic_unwind/src/gcc.rs

## Purpose

`gcc.rs` implements the main libgcc/libunwind-backed Rust panic unwinding path for Unix-like, GNU Windows, wasm-family, and other non-SEH targets.

## Important APIs and Data Structures

- `CANARY` is a per-runtime static used to distinguish this standard library instance from another Rust runtime.
- `Exception` is a stable ABI struct beginning with `_Unwind_Exception`, followed by the canary pointer and boxed panic payload.
- `panic` boxes an `Exception` and calls `_Unwind_RaiseException`.
- `cleanup` validates exception class and canary, then recovers the boxed payload.
- `RUST_EXCEPTION_CLASS` is the exception class identifier `MOZ\0RUST`.

## Control Flow

`panic` wraps the payload in an unwinder exception object with a cleanup callback, converts it to a raw pointer, and raises it through `_Unwind_RaiseException`. During cleanup after a catch, `cleanup` first rejects non-Rust exception classes, then checks the canary without reading the whole foreign object, converts owned Rust exceptions back into a `Box<Exception>`, and returns the payload.

If an exception is dropped without being caught, the nested `exception_cleanup` reconstructs and drops the boxed `Exception`, then calls `__rust_drop_panic`.

## Dependencies

The file depends on `alloc::boxed::Box`, `core::any::Any`, `core::ptr`, and the local `unwind` crate's `_Unwind_*` types and functions.

## Integration Points

`panic_unwind::src/lib.rs` selects this backend for most supported non-MSVC unwinding targets, including Unix-family targets, GNU Windows, PSP, Xous, Solid ASP3, Fortanix SGX, and wasm-family targets. It is the common bridge between compiler-generated landing pads and Rust panic payload storage.

## Risks

The `Exception` layout has ABI stability requirements: the first fields must remain compatible across compiler/std versions. Incorrect exception class or canary handling can confuse foreign exceptions with Rust panics. The cleanup callback must not leak or double-free the boxed exception object.

## Test and Build Signals

Representative unwind builds should link `_Unwind_RaiseException` and related unwinder symbols. Runtime signals include `catch_unwind` recovering Rust payloads, unhandled panics invoking `__rust_drop_panic`, and foreign exceptions being rejected through `__rust_foreign_exception`.
