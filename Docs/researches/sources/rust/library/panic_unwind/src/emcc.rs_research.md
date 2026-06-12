# Research: sources/rust/library/panic_unwind/src/emcc.rs

## Purpose

`emcc.rs` implements panic unwinding for Emscripten targets using C++ exception machinery rather than the usual libunwind path.

## Important APIs and Data Structures

- `TypeInfo` mirrors C++ `std::type_info` layout for exception typing.
- `EXCEPTION_TYPE_INFO` is the Rust panic type descriptor and `eh_catch_typeinfo` lang item.
- `Exception` stores a stable ABI canary, an `AtomicBool` caught flag, and an optional boxed panic payload.
- `cleanup` converts Emscripten catch data back into `Box<dyn Any + Send>`.
- `panic` allocates and throws a C++ exception with `__cxa_throw`.
- `exception_cleanup` drops unhandled payloads and reports dropped panics to `std`.

## Control Flow

`panic` allocates C++ exception storage, writes the Rust `Exception`, and throws it. `cleanup` receives catch metadata, begins the C++ catch, rejects foreign exceptions or mismatched canaries, prevents double cleanup using `caught.swap`, takes the payload out of the exception, ends the catch, and returns the payload. If the exception object is destroyed while still holding data, `exception_cleanup` drops the payload and invokes `__rust_drop_panic`.

## Dependencies

The backend depends on `alloc::boxed::Box`, `core::sync::atomic`, `core::{intrinsics, ptr}`, the local `unwind` crate for reason codes, `libc` C types, and Emscripten/C++ ABI symbols such as `__cxa_allocate_exception`, `__cxa_begin_catch`, `__cxa_end_catch`, and `__cxa_throw`.

## Integration Points

`panic_unwind::src/lib.rs` selects this backend for `target_os = "emscripten"` when `emscripten_wasm_eh` is not active. It connects Rust panic payloads to Emscripten's C++ exception runtime while preserving Rust-only catch behavior through the custom type info and canary.

## Risks

The C++ ABI layout is delicate. The canary and type info must distinguish this Rust runtime from foreign C++ exceptions and other Rust runtimes. Double cleanup aborts because cleanup cannot panic. Allocation failure maps to `_URC_FATAL_PHASE1_ERROR`, so callers must treat nonzero return as fatal.

## Test and Build Signals

Emscripten non-wasm-EH builds should link C++ EH symbols and compile the `eh_catch_typeinfo` lang item. Runtime `catch_unwind` should recover Rust payloads, while foreign exceptions or mismatched canaries should route to `__rust_foreign_exception`.
