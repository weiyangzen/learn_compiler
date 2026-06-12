# Research: sources/rust/compiler/rustc_codegen_gcc/src/base.rs

## Purpose

`base.rs` is the entry point for compiling one Rust codegen unit into a libgccjit-backed `ModuleCodegen<GccContext>`. It maps Rust visibility/linkage enums into GCC concepts, creates and configures the GCC JIT context, predefines and defines monomorphized items, emits the entry wrapper, finalizes debug info, and records a codegen cost estimate.

## Important APIs/Data Structures

- `compile_codegen_unit(tcx, cgu_name, target_info, lto_supported)` wraps `module_codegen` in a dep-graph task and returns the GCC module plus a nanosecond-based cost.
- `module_codegen(...)` creates the `Context`, configures GCC flags, constructs `CodegenCx`, and drives `MonoItemExt::predefine` and `MonoItemExt::define`.
- `visibility_to_gcc` and `symbol_visibility_to_gcc` exist under `feature = "master"` for Rust-to-GCC visibility mapping.
- `global_linkage_to_gcc` maps `rustc_hir::attrs::Linkage` to `gccjit::GlobalKind`.
- `linkage_to_gcc` maps function linkage to `gccjit::FunctionType`.
- `add_pic_option(context, relocation_model)` applies `-fno-pie`, `-fPIC`, or `-fPIE` to command and driver options.

## Control Flow

`compile_codegen_unit` starts profiling, gets the `CodegenUnit` dep node, and runs `module_codegen` through `tcx.dep_graph.with_task`. The inner function creates a fresh GCC context, enables exceptions when Rust panic strategy unwinds, computes disabled target features, and forces `-mavx` on x86-64 unless AVX is explicitly disabled.

The context is then populated with command-line options from `-C llvm-args`, backend defaults such as `-fno-strict-aliasing` and `-fwrapv`, crate-level `#![no_builtins]` behavior, code model, relocation model, target CPU, section flags, and debugging dump flags from `CG_GCCJIT_*` environment variables. It asks `LockedTargetInfo` whether target-dependent float and 128-bit integer types are supported, builds `CodegenCx`, then runs all CGU mono items once for predefinition and once for definition.

After mono item definition, it emits an entry wrapper if the CGU owns `main`, finalizes debug info when requested, and wraps the configured context in `GccContext` with LTO metadata and relocation model.

## Dependencies

- `rustc_codegen_ssa` supplies `ModuleCodegen`, `maybe_create_entry_wrapper`, and `MonoItemExt`.
- `rustc_middle` provides `TyCtxt`, dep-graph integration, and codegen-unit lookup.
- `rustc_session` and `rustc_target` supply debug info, relocation model, architecture, and code model decisions.
- Local integration depends on `CodegenCx`, `Builder`, `new_context`, `GccContext`, `LockedTargetInfo`, `SyncContext`, `LtoMode`, and `gcc_util::target_cpu`.

## Integration Points

- This file is the bridge from rustc's CGU scheduler into the GCC backend.
- The predefine/define split is critical for cross-reference resolution between functions and statics in the same CGU.
- `add_pic_option` is shared with later object emission paths because it adds both command and driver flags.
- Debug info finalization is delegated to `CodegenCx::debuginfo_finalize`.
- Target CPU and target feature handling feed GCC command-line options rather than per-function LLVM attributes.

## Risks

- Several linkage variants are `unimplemented!()`, including linkonce, weak ODR, common, and external weak function linkage, so unusual symbol-linkage cases can panic.
- The unconditional x86-64 AVX enablement is a workaround for intrinsic lowering and can affect generated code requirements unless explicitly disabled.
- `#![no_builtins]` is approximated through `-fno-tree-loop-distribute-patterns`; this only covers one class of GCC builtin-introducing transforms.
- Dump and keep-intermediate environment variables change backend behavior outside rustc option tracking.
- `LockedTargetInfo::supports_target_dependent_type` is called before compilation despite the comment warning that target-info calls can add `-fsyntax-only` on a context.
- Unsupported relocation models only print to stderr instead of becoming structured diagnostics.

## Test/Build Signals

- Build paths should exercise both `predefine` and `define` on CGUs containing functions, statics, and `main`.
- Linkage tests should cover external, internal, weak, and linkonce-like items to expose the current `unimplemented!()` cases.
- Target tests should vary relocation model, code model, `-C target-cpu`, `-C target-feature`, `-C function-sections`, and `#![no_builtins]`.
- x86-64 intrinsic tests that rely on SSE compare builtins are a signal for the forced `-mavx` workaround.
- Debug builds with `-C debuginfo` should confirm `debuginfo_finalize` causes GCC debug info emission.
