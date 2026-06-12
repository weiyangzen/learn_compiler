# Research: sources/rustc_codegen_gcc/src/base.rs

## Purpose

`base.rs` drives per-codegen-unit compilation for the GCC backend and provides mapping helpers from rustc visibility/linkage concepts to libgccjit function and global kinds.

## Important APIs/Data Structures

- `compile_codegen_unit()` wraps rustc dep-graph execution, measures codegen time, and returns `ModuleCodegen<GccContext>` plus a cost estimate.
- `module_codegen()` creates a libgccjit context, initializes `CodegenCx`, predefines mono items, defines them, creates the entry wrapper, and finalizes debuginfo.
- `visibility_to_gcc()` and `symbol_visibility_to_gcc()` map rustc visibility to libgccjit visibility under `feature = "master"`.
- `global_linkage_to_gcc()` and `linkage_to_gcc()` map HIR `Linkage` to `GlobalKind` and `FunctionType`.

## Control Flow

`compile_codegen_unit()` gets the `CodegenUnit`, runs `module_codegen()` as a dep-graph task, and converts elapsed time to a nanosecond cost. `module_codegen()` constructs a GCC context through `new_context()`, honors crate-level `#![no_builtins]` by disabling GCC loop-distribute patterns, permits unreachable blocks, queries target support for float and 128-bit C types, builds `CodegenCx`, predefines all mono items in deterministic order, defines them, optionally emits the Rust entry wrapper, finalizes debuginfo, and wraps the context in `GccContext`.

## Dependencies

The file depends on rustc monomorphization and dep-graph APIs, `MonoItemExt`, `maybe_create_entry_wrapper`, HIR crate attributes, rustc debug-info configuration, libgccjit linkage enums, `CodegenCx`, `Builder`, `gcc_util::new_context()`, and backend wrappers `GccContext`, `SyncContext`, and `LtoMode`.

## Integration Points

This is the source-to-GCC lowering entry for each CGU. It integrates with `builder.rs` through `MonoItemExt::<Builder>::predefine/define`, with `debuginfo.rs` through `debuginfo_finalize()`, and with `back/write.rs` through the returned `ModuleCodegen`.

## Risks

Several linkage variants are still `unimplemented!()`, including linkonce and common cases. The type-support query depends on a locked target-info object because calling libgccjit target-info APIs can alter context state. Cost estimation uses elapsed Rust codegen time rather than GCC compile cost. `#![no_builtins]` handling is a targeted workaround and may not cover all builtin-producing GCC passes.

## Test/Build Signals

Signals include successful multi-CGU builds, `#![no_builtins]` code avoiding generated builtin calls, entry-wrapper generation for binaries, debug-info builds, linkages used by statics/functions, and targets with or without native `i128` and floating-point type support.
