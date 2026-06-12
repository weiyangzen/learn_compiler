# Research: sources/rust/compiler/rustc_llvm/llvm-wrapper/SymbolWrapper.cpp

## Purpose

`SymbolWrapper.cpp` exposes object/bitcode symbol inspection helpers used by rustc's archive and linker-related code. It is derived from LLVM archive-writer logic because the LLVM C API does not expose all symbol-name and Arm64EC classification behavior needed by Rust.

## Important APIs and Data Structures

- `LLVMRustGetSymbols` iterates archive-eligible global defined symbols and reports each name through a Rust callback.
- `LLVMRustIs64BitSymbolicFile`, `LLVMRustIsECObject`, and `LLVMRustIsAnyArm64Coff` classify in-memory object or bitcode buffers.
- `isArchiveSymbol` filters `BasicSymbolRef` values by format-specific, global, and undefined flags.
- `getSymbolicFile` identifies file magic and creates `object::SymbolicFile` or bitcode `IRObjectFile` values with an `LLVMContext`.
- `withBufferAsSymbolicFile` is the shared buffer-to-symbolic-file helper for boolean classification callbacks.

## Control Flow

Each public API wraps a caller-provided byte buffer in an LLVM `MemoryBuffer` without copying ownership to LLVM. `getSymbolicFile` rejects non-symbolic file types, constructs bitcode symbolic files with a context, or constructs regular object/import files directly.

`LLVMRustGetSymbols` creates an `LLVMContext`, ensures the `SymbolicFile` is destroyed before the context, filters symbols with `isArchiveSymbol`, prints names into a null-terminated `SmallString`, and calls back into Rust. Errors are converted to strings and passed to the Rust error callback.

The Arm64EC helpers classify COFF object files, COFF import files, and IR bitcode by inspecting COFF machine values or the embedded target triple.

## Dependencies

The file uses LLVM object, COFF, IR object, target triple, memory buffer, small string, and raw stream APIs. It depends on `LLVMWrapper.h` for shared wrapper declarations and on LLVM archive-writer behavior for copied classification logic.

## Integration Points

Rust archive building and symbol extraction code calls this wrapper when creating or inspecting native archives. The callbacks let Rust own result collection and error propagation while C++ handles LLVM-only object internals.

## Risks

The callback receives pointers into a temporary buffer, so Rust must copy names during the callback. Errors inside `isArchiveSymbol` are fatal rather than recoverable. The copied LLVM archive-writer logic can drift from upstream behavior, especially for COFF, import libraries, bitcode triples, and Arm64EC classification.

## Test and Build Signals

Useful signals include archive creation tests for native object files, LLVM bitcode objects, COFF import libraries, Windows Arm64EC and Arm64 COFF inputs, non-symbolic file rejection, and callback error propagation. Build failures can also signal LLVM object API drift.
