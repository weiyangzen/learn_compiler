# Research: sources/rust/compiler/rustc_codegen_llvm/src/debuginfo/dwarf_const.rs

## Purpose

This file defines the DWARF constants used by LLVM debuginfo generation. It keeps constant values local to `rustc_codegen_llvm` while deriving most of them from `gimli` to reduce copy-paste errors.

## Important APIs/Data Structures

The `declare_constant!` macro re-exports a gimli DWARF constant with a local type and adds a compile-time assertion that the cast did not change the numeric value.

Constants cover type tags, language identifiers, attribute encodings, and expression operators. Examples include `DW_LANG_Rust`, `DW_ATE_signed`, `DW_OP_deref`, and `DW_OP_LLVM_fragment`.

## Control Flow

There is no runtime control flow. The module is compile-time constant definition only. Most constants are generated through the macro; a few LLVM-specific or directly specified operators are declared manually.

## Dependencies

The file depends on `gimli::constants` for canonical DWARF values and `libc::c_uint` for FFI-compatible integer types.

## Integration Points

Other debuginfo modules import these constants when constructing DI expressions and type metadata. `debuginfo/mod.rs` uses expression operators for variable locations; `metadata.rs` uses language and encoding constants for compile units and basic types; enum code uses `DW_TAG_const_type` for const static members in cpp-like enum wrappers.

## Risks

Manual constants such as `DW_OP_LLVM_fragment`, `DW_OP_constu`, and related expression opcodes must remain aligned with LLVM and DWARF expectations. A wrong numeric value can silently produce malformed debugger expressions.

## Test/Build Signals

Build-time assertions catch cast drift for gimli-backed constants. Runtime signals include LLVM verifier acceptance and debuggers correctly interpreting variable fragments, pointer dereferences, scalable vector expressions, and Rust compile-unit language tags.
