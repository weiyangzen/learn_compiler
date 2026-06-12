# Research: sources/rustc_codegen_gcc/src/mono_item.rs

## Purpose

This file predefines monomorphized functions and statics before their bodies are generated. It gives rustc_codegen_ssa a GCC-backed implementation of `PreDefineCodegenMethods` for symbol declarations.

## Important APIs and Data Structures

The important APIs are `predefine_static` and `predefine_fn` on `CodegenCx`. They use `Instance`, `DefId`, `Linkage`, `Visibility`, `CodegenFnAttrFlags`, `FnAbiOf`, `LayoutOf`, `attributes::from_fn_attrs`, `base::linkage_to_gcc`, and feature-gated GCC visibility attributes.

## Control Flow

`predefine_static` resolves codegen attributes, handles nested statics with a dummy unit type, computes a GCC layout type, defines a global, marks TLS/link-section details, and records the instance. `predefine_fn` computes the function ABI, declares the function, applies attributes and visibility, then stores declarations by symbol and instance.

## Dependencies

It depends on `CodegenCx`, `LayoutGccExt`, backend attribute/linkage helpers, rustc middle type/layout data, and libgccjit function/global declaration APIs.

## Integration Points

It integrates with rustc's mono item collection and later codegen paths that look up predeclared functions/statics from `instances`, `functions`, and `function_instances`. Visibility handling also integrates with compiler-builtins and LTO/linking behavior.

## Risks

Risks include missing linkage/comdat/link-section details noted by FIXMEs, incorrect dummy typing for nested statics, visibility mismatches for compiler-builtins, and ABI drift if `declare_fn` or `fn_abi_of_instance` changes contract.

## Test and Build Signals

Signals are successful separate codegen tests, static/function visibility tests, compiler-builtins builds, LTO tests, and regressions in `tests/run/static.rs` or sepcomp/LTO entries in the failing lists.
