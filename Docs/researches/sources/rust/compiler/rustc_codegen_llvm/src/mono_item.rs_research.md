# Research: sources/rust/compiler/rustc_codegen_llvm/src/mono_item.rs

## Purpose

`mono_item.rs` implements LLVM backend predefinition for monomorphized functions and statics. It creates LLVM declarations/globals before full codegen, assigns linkage/visibility/COMDAT state, records instances, emits foreign-item aliases, and decides when symbols can be marked `dso_local`.

## Important APIs and Data Structures

- `PreDefineCodegenMethods` implementation on `CodegenCx` provides `predefine_static` and `predefine_fn`.
- `predefine_without_aliases` declares functions, sets linkage, link section, COMDAT, visibility, and DSO locality.
- `add_static_aliases` creates LLVM aliases for static symbol aliases.
- `add_function_aliases` emits wrapper functions for function aliases instead of LLVM aliases.
- `assume_dso_local`, `set_visibility`, and `should_assume_dso_local` implement symbol locality policy.

## Control Flow

Static predefinition computes the static's LLVM type, defines a global, sets symbol properties, adds static aliases, and inserts the instance into the backend instance map. Function predefinition declares the function from its `FnAbi`, adds function aliases, and records the instance.

Function aliases are lowered by predefining a second function symbol with the alias name, creating an entry block, collecting alias parameters with `llvm::get_param`, calling the original function, and returning either void or the call value based on the return `PassMode`. DSO locality is decided by linkage, visibility, crate type, architecture, relocation model, thread-local status, and direct-access-external-data settings.

## Dependencies

The file depends on rustc middle/type/layout APIs, codegen SSA traits, target call ABI data, session target information, `Builder`, `CodegenCx`, `FnAbiLlvmExt`, `LayoutLlvmExt`, `base` linkage/visibility helpers, and LLVM global/function APIs.

## Integration Points

This code sits between monomorphization partitioning and actual function/static body codegen. It feeds the `instances` map used later by code generation, participates in foreign item symbol aliases, respects target COMDAT support, and affects linker-visible symbol behavior for executables, DSOs, compiler-builtins, PIE/static relocation models, COFF/ELF/Darwin, PowerPC64, and TLS variables.

## Risks

Alias handling is target-sensitive: function aliases become wrappers because Mach-O function symbols may need architecture attributes not supported on aliases, while static aliases still need address identity. Incorrect DSO locality can cause invalid direct accesses, copy relocation issues, or missed optimizations. Duplicate instance insertion for aliases is asserted. Return handling must match `FnAbi` pass modes to avoid malformed wrapper functions.

## Test and Build Signals

Signals include symbol/linkage codegen tests, foreign-item alias tests, multi-CGU generic COMDAT behavior, Mach-O alias behavior, compiler-builtins visibility tests, TLS and relocation-model tests, and successful linking of executables and libraries across COFF, ELF, Darwin, and PowerPC64 targets.
