# Research: sources/rust/compiler/rustc_codegen_llvm/src/back/archive.rs

## Purpose

`back/archive.rs` provides the LLVM backend's archive builder adapter. It uses the generic `object`-crate archive writer from `rustc_codegen_ssa`, while supplying LLVM-backed object inspection for file kinds the `object` crate cannot fully inspect, notably LLVM bitcode and COFF bigobj-related formats.

## Important APIs and Data Structures

- `LlvmArchiveBuilderBuilder` implements `ArchiveBuilderBuilder` and creates `ArArchiveBuilder` instances.
- `LLVM_OBJECT_READER` is an `ObjectReader` that delegates symbol extraction and object classification to LLVM where needed.
- `get_llvm_object_symbols` calls `LLVMRustGetSymbols` and bridges LLVM's callback API into Rust `io::Result` callbacks.
- `llvm_is_64_bit_object_file`, `llvm_is_ec_object_file`, and `llvm_is_any_arm64_coff` classify object buffers using LLVM FFI.

## Control Flow

Archive creation enters through `new_archive_builder`, which returns an `ArArchiveBuilder` configured with `LLVM_OBJECT_READER`. During symbol table construction, `get_llvm_object_symbols` boxes the caller callback, invokes `LLVMRustGetSymbols`, and receives each symbol name through a C callback. Callback errors are boxed and returned through the C ABI. If LLVM reports an error for recognized bitcode magic values, the code prints a warning and continues without archive symbol-table entries for that bitcode. Non-bitcode errors are returned as `io::Error`.

## Dependencies

The module depends on `rustc_codegen_ssa::back::archive` for the generic archive builder traits and default object reader, `rustc_session::Session`, and LLVM FFI object helpers. It uses C string and void-pointer conversions to bridge the callback interface.

## Integration Points

This builder is selected by the LLVM codegen backend when rustc needs to construct static archives or rlibs. Its symbol extraction behavior affects downstream linkers and LTO consumers, because archive indexes may include native object symbols while newer or unreadable bitcode may be intentionally omitted from the symbol table.

## Risks

The callback bridge is unsafe and must preserve the boxed callback and boxed error ownership conventions exactly. Treating unreadable bitcode as non-fatal is deliberate, but it assumes the final linker can handle the bitcode directly or ignore the archive symbol table. Classification helpers must remain aligned with LLVM's supported object formats, especially for Windows ARM64EC and COFF bigobj handling.

## Test and Build Signals

Useful signals include successful rlib/staticlib creation, archive symbol-table tests with native objects, LLVM bitcode, and COFF bigobj files, Windows ARM64EC/ARM64 COFF builds, and link tests with lld, mold, wild, and traditional linkers. Error-path testing should verify callback errors propagate and invalid non-bitcode objects fail rather than being silently accepted.
