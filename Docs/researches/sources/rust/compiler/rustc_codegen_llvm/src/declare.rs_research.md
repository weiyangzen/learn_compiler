# Research: sources/rust/compiler/rustc_codegen_llvm/src/declare.rs

## Purpose

This file centralizes declaration and definition helpers for LLVM functions and globals. It wraps LLVM "get or insert" APIs and applies Rust backend conventions such as call conventions, visibility, unnamed address, red-zone attributes, GPU convergence attributes, and sanitizer type metadata.

## Important APIs/Data Structures

`declare_simple_fn` is the low-level function declaration helper for `SimpleCx`. `declare_raw_fn` adds target/session attributes for a full `CodegenCx`.

`GenericCx::declare_global`, `declare_global_in_addrspace`, `define_global`, `get_declared_value`, and `get_defined_value` manage LLVM globals.

`CodegenCx::declare_cfn`, `declare_entry_fn`, and `declare_fn` are higher-level function declaration APIs for C ABI functions, entry functions, and Rust functions.

## Control Flow

Function declaration starts with `LLVMRustGetOrInsertFunction`, then sets call convention, unnamed address, and visibility. `declare_raw_fn` adds convergent attributes for GPU-like targets, `NoRedZone` when configured, and non-lazy-bind attributes.

`declare_fn` declares a Rust function with ABI-derived LLVM type and calling convention, applies ABI attributes, then optionally attaches CFI or KCFI metadata. CFI mode emits all combinations of generalize-pointers, normalize-integers, and concrete-self options depending on whether a monomorphized instance is known. KCFI emits a single compatible type ID based on enabled options.

Global declaration uses LLVM get-or-insert global APIs. `define_global` returns `None` if a non-declaration value already exists with the requested name, letting callers diagnose user-caused duplicate symbol definitions.

## Dependencies

The file depends on ABI-to-LLVM lowering (`FnAbiLlvmExt`), LLVM attribute helpers, sanitizer type ID generation, target/session configuration, `GenericCx`/`CodegenCx`/`SimpleCx`, and LLVM value/global APIs.

## Integration Points

Other LLVM backend modules call this layer instead of raw LLVM declaration APIs. Duplicate global detection integrates with diagnostics such as `SymbolAlreadyDefined`. Sanitizer metadata attached here feeds LLVM CFI/KCFI passes.

## Risks

Incorrect visibility on declarations can cause linker errors. Missing ABI attributes or sanitizer metadata can cause ABI mismatches or sanitizer false negatives. `define_global` only detects already-defined LLVM values, so callers still need to report appropriate diagnostics.

## Test/Build Signals

Signals include correct LLVM IR declarations for Rust and C functions, sanitizer CFI/KCFI metadata presence when enabled, duplicate `no_mangle`/`export_name` globals producing diagnostics, and target-specific attributes such as `convergent` or `noredzone` appearing when configured.
