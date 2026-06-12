# Research: sources/rust/compiler/rustc_codegen_llvm/src/base.rs

## Purpose

`base.rs` performs the initial MIR-to-LLVM-module codegen for one codegen unit. It creates the LLVM module/context, predefines and defines all mono items, emits runtime support globals such as used lists, coverage, Objective-C metadata, debug info, and offload globals, and provides small helper mappings for globals, linkage, visibility, sections, and sanitizer variable attributes.

## Important APIs and Data Structures

- `ValueIter` is an iterator over LLVM globals using `LLVMGetFirstGlobal` and `LLVMGetNextGlobal`.
- `iter_globals` constructs `ValueIter` for a module.
- `compile_codegen_unit` is the public entry point that runs codegen under the dependency graph and returns a `ModuleCodegen<ModuleLlvm>` plus estimated LLVM cost.
- The nested `module_codegen` function performs the actual module construction and mono-item definition.
- `set_link_section` applies a Rust `#[link_section]` to an LLVM value.
- `linkage_to_llvm` and `visibility_to_llvm` map rustc linkage/visibility enums to LLVM enums.
- `set_variable_sanitizer_attrs` applies no-sanitize markers to global variables based on disabled sanitizer sets.

## Control Flow

`compile_codegen_unit` records start time, obtains the codegen-unit dep node, and executes `module_codegen` through the dependency graph with result hashing. The elapsed codegen time becomes a cost estimate for later LLVM scheduling.

`module_codegen` creates `ModuleLlvm` and a `CodegenCx`, optionally declares host offload globals, obtains mono items in deterministic order, predefines every item, then defines every item. It creates a `main` entry wrapper when needed and applies sanitizer attributes to it. After item definitions, it emits Objective-C metadata when referenced, finalizes coverage maps, creates `llvm.used` and `llvm.compiler.used`, performs static RAUW/delete operations after used lists exist, and finalizes debug info if enabled. Dropping the codegen context leaves a finished `ModuleCodegen::new_regular`.

## Dependencies

The file depends on `rustc_codegen_ssa` mono-item and entry-wrapper traits, `TyCtxt` dependency graph APIs, codegen function attributes, target sanitizer sets, session debug/offload configuration, `ModuleLlvm`, `CodegenCx`, the LLVM wrapper module, `Builder`, `attributes`, and GPU offload global declarations.

## Integration Points

This is the front of the LLVM backend pipeline. Its output flows into `back/write.rs::optimize`, LTO, and final codegen. `iter_globals` is reused by `write.rs` to synthesize MSVC import globals. Linkage, visibility, link-section, and sanitizer helpers are used by declaration/definition code elsewhere in the backend.

## Risks

The predefine-before-define ordering is required so mono items can reference each other. `llvm.used` and `llvm.compiler.used` must be created before replacing/deleting statics scheduled for RAUW. Offload globals are only declared for host/test offload on non-GPU targets; changing that condition can affect offload ABI. Coverage, Objective-C metadata, and debug finalization must run after item generation but before the module is handed to optimization. Cost estimation from wall-clock codegen time is approximate but influences scheduling.

## Test and Build Signals

Signals include successful per-CGU codegen, deterministic output ordering, incremental dep-graph reuse, correct entry-wrapper generation, coverage map emission, Objective-C module metadata on relevant targets, debug info finalization, valid `llvm.used`/`llvm.compiler.used` retention, MSVC import generation via global iteration, and sanitizer no-instrumentation attributes on variables.
