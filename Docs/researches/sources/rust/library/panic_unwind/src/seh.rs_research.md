# Research: sources/rust/library/panic_unwind/src/seh.rs

## Purpose
This file implements Rust panic unwinding on Windows MSVC targets using Structured Exception Handling through the C++ runtime entry point `_CxxThrowException`. It builds the MSVC exception metadata needed to make Rust panics look like a C++ exception named `rust_panic`, while preserving the Rust payload as `Box<dyn Any + Send>`.

## Important APIs/Data Structures
The central payload structure is `Exception`, a `repr(C)` object containing a stable ABI canary pointer to `_TypeDescriptor` and an optional panic payload. The `_ThrowInfo`, `_CatchableTypeArray`, `_CatchableType`, `_PMD`, and `_TypeDescriptor` structs mirror MSVC C++ exception metadata. The architecture-specific `ptr_t` abstracts real pointers on x86 versus 32-bit image-relative offsets on non-x86 Windows MSVC. Public integration within `panic_unwind` is via `pub(crate) unsafe fn panic(data)` and `pub(crate) unsafe fn cleanup(payload)`.

## Control Flow
`panic` forwards to `throw_exception(Some(data))`. `throw_exception` wraps the payload in `ManuallyDrop<Exception>`, initializes the mutable static MSVC metadata using sequentially consistent atomic stores, then calls `_CxxThrowException`. The C++ runtime invokes `exception_cleanup` if the exception is destroyed and `exception_copy` if a copy is requested. `cleanup` is called from Rust's catch path, validates that the payload is non-null and has the expected canary, then takes the boxed payload out of the exception.

## Dependencies
The implementation depends on `alloc::boxed::Box`, `core::any::Any`, C FFI types, `ManuallyDrop`, compiler intrinsics for atomic stores, the MSVC CRT symbols `_CxxThrowException` and `TYPE_INFO_VTABLE`, and the target-provided `__ImageBase` symbol for image-relative pointer encoding.

## Integration Points
The `TYPE_NAME` string must match the compiler-generated type descriptor used by `compiler/rustc_codegen_llvm/src/intrinsic.rs`. The unwind mechanism assumes compiler-generated landing pads use `__CxxFrameHandler3` and that Rust's `try` intrinsic catches the generated exception. Runtime hooks `super::__rust_drop_panic()` and `super::__rust_foreign_exception()` report exceptional cases back to the broader panic runtime.

## Risks
The mutable static metadata is updated at runtime because 64-bit MSVC requires image-relative offsets that Rust cannot express in statics. Concurrent panics rely on atomic writes to avoid malformed metadata. Pointer provenance is intentionally exposed for FFI. A mismatch in `TYPE_NAME`, metadata layout, ABI calling convention, canary stability, or cleanup ownership would cause lost payloads, foreign-exception confusion, double drops, or unwind failure.

## Test/Build Signals
This path is exercised by Windows MSVC panic/unwind tests and by any build using `panic_unwind` on SEH targets. Useful signals are successful MSVC `panic=unwind` tests, cross-language unwind edge tests, and compiler/runtime tests around `catch_unwind`, double panic during drop, and foreign exception handling.
