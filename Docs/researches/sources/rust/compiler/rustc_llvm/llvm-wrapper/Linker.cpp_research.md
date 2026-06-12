# Research: sources/rust/compiler/rustc_llvm/llvm-wrapper/Linker.cpp

## Purpose

`Linker.cpp` wraps LLVM bitcode module linking for Rust codegen. It exposes a C ABI for creating a linker around a destination module, freeing it, and adding another module from an in-memory bitcode buffer.

## Important APIs and Data Structures

- `RustLinker` owns an `llvm::Linker` for a destination `Module` and stores a reference to that module's `LLVMContext`.
- `LLVMRustLinkerNew(LLVMModuleRef)` unwraps a Rust/LLVM module reference and allocates a `RustLinker`.
- `LLVMRustLinkerFree(RustLinker *)` deletes the allocated wrapper.
- `LLVMRustLinkerAdd(RustLinker *, char *BC, size_t Len)` copies bitcode bytes into an LLVM memory buffer, lazily parses a source module, links it into the destination, and returns a boolean success indicator.

## Control Flow

Creation unwraps the destination module and constructs a heap-allocated `RustLinker`. Adding a module first copies the incoming byte slice with `MemoryBuffer::getMemBufferCopy`, then calls `getLazyBitcodeModule` with the destination context. If parsing returns an LLVM `Error`, the wrapper stores the error text via `LLVMRustSetLastError` and returns `false`.

On successful parsing, the source module is moved into `Linker::linkInModule`. If linking fails, the wrapper records an empty last-error string and returns `false`; otherwise it returns `true`. Freeing simply deletes the wrapper.

## Dependencies

- Includes `LLVMWrapper.h` for common FFI declarations and `LLVMRustSetLastError`.
- Uses LLVM `BitcodeReader`, `Module`, `Linker`, and `MemoryBuffer`.
- Relies on LLVM C API wrapper types such as `LLVMModuleRef`, `unwrap`, and LLVM context ownership conventions.
- Depends on callers passing valid bitcode bytes and a live destination module.

## Integration Points

- Rust codegen can use this wrapper to link serialized LLVM bitcode modules into a destination LLVM module without exposing C++ `Linker` directly.
- Error messages are passed back through the common `LLVMRustSetLastError` channel used by other rustc LLVM wrappers.
- The destination module's context is reused for lazy bitcode parsing, keeping all linked modules in the same LLVM context.

## Risks

- `LLVMRustLinkerAdd` copies the bitcode buffer, which is safe for caller lifetimes but can be costly for large modules.
- Link failures currently set an empty error string, so diagnostics may be less informative than bitcode parse failures.
- The `RustLinker` stores a context reference tied to the destination module; callers must not destroy the module before freeing the linker.
- ABI uses raw pointers and manual `new`/`delete`; double-free, null pointer, or invalid module references are caller-side safety hazards.
- LLVM linking semantics can change with LLVM upgrades, especially around lazy bitcode modules and symbol resolution.

## Test and Build Signals

- Native compilation of `rustc_llvm` validates LLVM linker and bitcode reader APIs.
- Codegen tests that perform LTO, bitcode embedding, or module linking exercise this wrapper indirectly.
- Negative tests with malformed bitcode should verify that `LLVMRustLinkerAdd` returns failure and populates last error.
- Memory and sanitizer runs are useful for validating ownership of `RustLinker`, destination modules, and copied bitcode buffers.
