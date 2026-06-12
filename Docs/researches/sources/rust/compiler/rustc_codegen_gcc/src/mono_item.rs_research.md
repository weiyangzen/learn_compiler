# Research: sources/rust/compiler/rustc_codegen_gcc/src/mono_item.rs

## Purpose

`mono_item.rs` predefines monomorphized statics and functions for the GCC backend before their bodies are code-generated. It bridges rustc's mono-item planning to libgccjit declarations and stores those declarations in backend lookup maps.

## Important APIs/Data Structures

The key API is the `PreDefineCodegenMethods` implementation for `CodegenCx`. `predefine_static` handles `DefKind::Static`, TLS flags, link sections, visibility, and the `instances` map. `predefine_fn` computes `FnAbi`, sets linkage, declares a GCC function, applies attributes, handles compiler-builtins visibility, and records declarations in `functions` and `function_instances`.

## Control Flow

For statics, the code obtains codegen attributes, creates a mono `Instance`, chooses a dummy unit type for nested statics, lowers the layout to a GCC type, defines the global, and caches it. For functions, it asserts fully resolved generic args, computes ABI, declares the function with the current linkage, applies rustc attributes, adjusts visibility, and inserts both name and instance mappings.

## Dependencies

Dependencies include rustc HIR linkage and definition metadata, `DefId`, `Instance`, layout and ABI traits, `CodegenFnAttrFlags`, local `CodegenCx`, `LayoutGccExt`, and local `attributes`/`base` helpers. `feature = "master"` gates libgccjit visibility attributes.

## Integration Points

This file integrates with rustc_codegen_ssa's mono-item pipeline. Later codegen looks up these predefined globals/functions when emitting references and bodies, so symbol names and ABI declarations must match the rest of the backend.

## Risks

Risks include declaring a function with a mismatched ABI, missing link section or comdat semantics, incorrect visibility for compiler-builtins, and nested static type assumptions. The FIXME comments identify linkage and section handling still incomplete.

## Test/Build Signals

Signals are successful compilation of crates with statics, TLS, compiler-builtins, and externally visible functions. Duplicate symbol, missing symbol, or wrong-call ABI failures often trace back to predefinition behavior.
