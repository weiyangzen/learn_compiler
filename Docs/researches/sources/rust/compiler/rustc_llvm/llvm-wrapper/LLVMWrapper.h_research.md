# Research: sources/rust/compiler/rustc_llvm/llvm-wrapper/LLVMWrapper.h

## Purpose

`LLVMWrapper.h` is the common header for rustc's LLVM C++ wrapper files. It centralizes LLVM warning suppression, LLVM version comparison macros, core opaque FFI declarations, Rust string output bridging, and a small buffer struct used by wrapper APIs.

## Important APIs and Data Structures

- `LLVM_VERSION_GE` and `LLVM_VERSION_LT` compare the configured LLVM major/minor version at preprocessor time.
- `LLVMRustSetLastError(const char *)` is an extern C error-reporting hook implemented on the Rust side.
- `LLVMRustResult` is a simple success/failure result enum for C ABI boundaries.
- Opaque FFI typedefs include `RustStringRef`, `LLVMTwineRef`, and `LLVMSMDiagnosticRef`.
- `LLVMRustStringWriteImpl` is the Rust-side append function used by C++ streams.
- `RawRustStringOstream` adapts `llvm::raw_ostream` to append into a Rust-owned string buffer.
- `LLVMRustBuffer` wraps a `std::string` for APIs that need an owned C++ buffer.

## Control Flow

The only real control flow is in `RawRustStringOstream`. LLVM code writes bytes through `write_impl`, which forwards the pointer and length to `LLVMRustStringWriteImpl` and advances `Pos`. `current_pos` returns the tracked byte position. The destructor calls `flush()` because LLVM raw streams require flushing before destruction.

Version macros are evaluated by the preprocessor in wrapper source files that need conditional LLVM API compatibility.

## Dependencies

- Includes `SuppressLLVMWarnings.h` before LLVM headers to control diagnostics from LLVM includes.
- Includes `llvm/Config/llvm-config.h` for LLVM version macros.
- Includes `llvm/Support/raw_ostream.h` for the stream base class.
- Uses standard `<cstddef>` and `<cstdint>` for FFI-safe integer and size types.
- Depends on Rust-side implementations of `LLVMRustSetLastError` and `LLVMRustStringWriteImpl`.

## Integration Points

- All local wrapper C++ files can include this header for consistent ABI types and helper stream behavior.
- Rust FFI declarations must match the typedefs, enum representation assumptions, and function names here.
- Coverage and diagnostic wrappers use `RawRustStringOstream` to return LLVM-generated text or bytes into Rust buffers.
- Error-producing wrappers call `LLVMRustSetLastError` so Rust code can retrieve or report LLVM failures.

## Risks

- C++ enum layout for `LLVMRustResult` must remain compatible with Rust declarations if mirrored.
- `RawRustStringOstream` assumes the Rust output sink remains valid for the stream lifetime and can accept arbitrary byte slices.
- Error strings passed through `LLVMRustSetLastError` must be copied immediately by Rust callers when sourced from temporaries.
- Version macros need careful parentheses; changing them can silently select wrong compatibility branches.
- Header-level changes affect all wrapper files and therefore have broad native build impact.

## Test and Build Signals

- Compiling every `llvm-wrapper/*.cpp` file validates include order, LLVM version macros, and raw stream overrides.
- FFI smoke tests that return strings from LLVM wrappers validate `LLVMRustStringWriteImpl` and `RawRustStringOstream`.
- Link-time success validates that Rust provides the extern C hooks declared here.
