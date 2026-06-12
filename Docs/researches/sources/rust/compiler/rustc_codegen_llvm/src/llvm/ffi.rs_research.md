# Research: sources/rust/compiler/rustc_codegen_llvm/src/llvm/ffi.rs

## Purpose

`ffi.rs` is the Rust declaration layer for LLVM interop in `rustc_codegen_llvm`. It binds the stable LLVM-C API (`LLVM*`) and rustc's C++ wrapper API (`LLVMRust*`) while defining Rust-side ABI mirrors for LLVM enums, flags, opaque handles, callbacks, and helper wrapper types.

## Important APIs and Data Structures

- `Bool`, `TRUE`, `FALSE`, and `ToLlvmBool` model LLVM-C `LLVMBool` as an `int` ABI rather than Rust `bool`.
- `RawEnum<T>` protects Rust from immediate UB when LLVM returns an enum discriminant newer than rustc's Rust-side enum.
- ABI mirror enums include `CallConv`, `Linkage`, `Visibility`, `AttributeKind`, `TypeKind`, `AtomicOrdering`, `Opcode`, `RelocModel`, `CodeModel`, `DiagnosticKind`, and debug-related enums.
- Opaque extern types include `Module`, `Context`, `Type`, `Value`, `Metadata`, `BasicBlock`, `TargetMachine`, `Buffer`, `ThinLTOData`, and `DiagnosticInfo`.
- Bitflags include debug info flags, allocation-kind flags, and GEP no-wrap flags.
- Extern declarations cover contexts/modules, types, constants, metadata, globals, functions, intrinsics, builders, EH pads, arithmetic, memory, casts, comparisons, atomics, pass managers, debug info builders, diagnostics, target machines, output writing, ThinLTO, linking, symbol extraction, offload support, and sanitizer metadata.

## Control Flow

The file has almost no runtime control flow of its own. Its logic is primarily conversion and declaration: `Bool::from_bool`, `Bool::is_true`, `Debug for Bool`, `ToLlvmBool`, and `RawEnum::to_rust`. All meaningful execution happens after other code calls these extern functions through `unsafe` wrappers in neighboring modules.

Feature-gated control exists for LLVM offload: with `llvm_offload`, real extern functions are imported; without it, fallback functions panic with `unimplemented!`.

## Dependencies

The file depends on `libc` C types, `bitflags`, `std::ptr`, `std::num::NonZero`, `RustString`, `MetadataKindId`, the local `TryFromU32` derive macro, and debug-info type aliases from the same module tree. Its declarations must match LLVM headers and rustc's `RustWrapper.cpp` static assertions.

## Integration Points

This is the lowest-level interface consumed by `llvm/mod.rs`, builders, debuginfo, backend write/LTO code, type lowering, metadata construction, diagnostics, and target feature queries. Most safer codegen APIs are small wrappers around these declarations, so signature changes here ripple through the whole LLVM backend.

## Risks

The main risk is ABI drift: enum discriminants, struct layout, bool layout, pointer ownership, nullability, callback signatures, or feature-gated wrapper availability can become inconsistent with LLVM or rustc's C++ wrappers. Lifetime annotations are documentation plus Rust-side discipline; LLVM still owns most pointees. Misclassified `safe fn` externs or unchecked nullable pointers can create UB. String pointer/length APIs also require exact byte lengths and stable backing storage during calls.

## Test and Build Signals

Strong signals include successful `rustc_codegen_llvm` builds against the configured LLVM version, wrapper static assertions passing in the C++ side, LLVM IR generation tests, debug-info tests, LTO/ThinLTO tests, sanitizer/codegen tests, and target-feature printing. Failures often surface as link errors for missing wrappers, enum conversion panics, LLVM verifier errors, or backend crashes.
