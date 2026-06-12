# Research: sources/rust/compiler/rustc_llvm/llvm-wrapper/RustWrapper.cpp

## Purpose

`RustWrapper.cpp` is the broad C++ FFI surface for LLVM operations that rustc needs but cannot express through LLVM's stable C API. It wraps error handling, module and value lookup, attributes, debug metadata, diagnostics, IRBuilder helpers, offload support, buffers, intrinsic upgrades, compression capability checks, and fixed metadata ID assertions.

## Important APIs and Data Structures

- Process/error APIs: `LLVMRustInstallErrorHandlers`, `LLVMRustDisableSystemDialogsOnCrash`, `LLVMRustGetLastError`, and `LLVMRustSetLastError`.
- Module/value APIs: `LLVMRustSetNormalizedTarget`, `LLVMRustGetNamedValue`, `LLVMRustGetOrInsertFunction`, `LLVMRustGetOrInsertGlobalInAddrspace`, `LLVMRustGetOrInsertGlobal`, `LLVMRustSetDSOLocal`, and `LLVMRustGetMangledName`.
- Attribute bridge: `LLVMRustAttributeKind`, `fromRust`, `LLVMRustCreateAttrNoValue`, alignment/dereferenceable/byval/sret/element-type/UWTable/allocsize/range/allockind/memory-effects constructors, and function/callsite add/remove/query helpers.
- Debug info bridge: enums for DI flags, subprogram flags, compile-unit emission/name-table/checksum choices, and many `LLVMRustDIBuilderCreate*` wrappers.
- Diagnostic bridge: `LLVMRustContextConfigureDiagnosticHandler`, `LLVMRustGetDiagInfoKind`, `LLVMRustUnpackOptimizationDiagnostic`, `LLVMRustUnpackInlineAsmDiagnostic`, and `LLVMRustUnpackSMDiagnostic`.
- Buffer and utility APIs include `LLVMRustBufferFree`, `LLVMRustBufferPtr`, `LLVMRustBufferLen`, memory intrinsic builders, builder-position helpers, constant integer extractors, sanitizer metadata setters, and intrinsic upgrade checks.

## Control Flow

Fatal and allocation error handlers are installed early so LLVM backend failures use rustc-specific messages and exit behavior. Most wrappers unwrap LLVM C handles, call the corresponding LLVM C++ method, and re-wrap the result or write data to `RustStringRef`/`LLVMRustBuffer`.

Attribute creation maps Rust ABI discriminants to LLVM `Attribute` values, with special handling for newer capture info and memory-effect attributes. Debug metadata functions translate Rust enum flags to LLVM `DIBuilder` calls and return metadata handles consumed by Rust-side codegen.

Diagnostic configuration installs a custom `DiagnosticHandler` into an `LLVMContext`. It filters optimization remarks, optionally streams YAML remarks to a file, forwards diagnostics to a Rust callback, and answers LLVM's remark-enabled queries. Source-manager and inline-asm diagnostics are unpacked into Rust-friendly strings, levels, cookies, locations, and ranges.

Conditional `OFFLOAD` code packages device bitcode into LLVM offload binaries, embeds host buffers into modules, and clones/re-maps offload functions. The end of the file statically checks fixed metadata-kind IDs against LLVM constants to catch ABI drift at compile time.

## Dependencies

The wrapper uses LLVM core, analysis, debug-info, object, bitcode, remarks, compression, signals, timers, IRBuilder, cloning, and value-mapping APIs. It depends on `LLVMWrapper.h` for handle conversions and Rust ABI types, and uses platform-specific low-level `write` for allocation-failure reporting.

## Integration Points

`rustc_codegen_llvm` calls these functions through FFI for codegen details such as attributes, metadata, diagnostics, sanitizer flags, and LLVM context setup. The metadata and DWARF opcode static assertions integrate with Rust-side constants in codegen modules. Remark streaming integrates with rustc optimization diagnostics and PGO hotness reporting. Optional offload wrappers connect GPU/offload compilation paths when LLVM is built with offload support.

## Risks

`LLVMRustAttributeKind` and all diagnostic/debug enum layouts must stay synchronized with Rust declarations. Ownership boundaries are subtle for diagnostic handlers, remark streamers, `LastError`, `LLVMRustBuffer`, and returned Twine/metadata references. LLVM version changes can alter attribute availability, remark serializer ownership, metadata IDs, or intrinsic behavior. Some wrappers assume valid input kinds and use casts or fatal errors rather than recoverable errors.

## Test and Build Signals

Build signals include compiling against supported LLVM versions with and without `OFFLOAD`, zlib, and zstd. Runtime signals include correct attribute emission in LLVM IR, valid debuginfo under debuggers, expected optimization remarks, inline assembly diagnostics with source ranges, successful sanitizer metadata suppression, correct 128-bit constant extraction, and backend tests that exercise intrinsic upgrades and fixed metadata IDs.
