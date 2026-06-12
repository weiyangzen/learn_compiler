# Research: sources/rust/compiler/rustc_codegen_llvm/src/context.rs

## Purpose

`context.rs` defines the LLVM codegen context types and module initialization logic for `rustc_codegen_llvm`. It creates LLVM modules with target data-layout and module flags, owns per-codegen-unit caches and state, exposes helper methods for metadata, intrinsics, Objective-C flags, exception personalities, coverage/debug contexts, and implements the common context traits expected by generic rustc codegen.

The file is the state hub for the backend: builders, constant lowering, callee resolution, coverage generation, debug info, and offload lowering all use data stored here.

## Important APIs and Data Structures

- `SCx` is the small context containing `llmod`, `llcx`, and the target-sized integer type.
- `GenericCx<'ll, T>` wraps either `SCx` or `FullCx`.
- `SimpleCx` is a movable, reduced context for code that does not need `TyCtxt`.
- `CodegenCx` is the full per-CGU context.
- `FullCx` stores `TyCtxt`, `CodegenUnit`, caches for instances/intrinsics/vtables/types/constants, debug and coverage contexts, EH state, Objective-C caches, used statics, RAUW lists, and offload caches.
- `create_module` constructs and configures an LLVM module.
- `CodegenCx::new` creates the full context for a CGU.
- Generic metadata helpers include `create_metadata`, `set_metadata_node`, `module_add_named_metadata_node`, `global_add_metadata_node`, and `global_set_metadata_node`.
- `get_intrinsic` and `declare_intrinsic` cache LLVM intrinsic declarations and special C-like intrinsics.

## Control Flow

`create_module` creates an LLVM module, computes the target data layout string, applies compatibility adjustments for LLVM versions and architectures, compares it with LLVM target-machine data layout, then sets normalized target, PIC/PIE level, code model, sanitizer flags, CFI/KCFI flags, Control Flow Guard, branch protection, CF protection, VFE, EH continuation guard, return thunk flags, small-data threshold, `llvm.ident`, RISC-V ABI metadata, and user-provided module flags.

`CodegenCx::new` calculates DLL-storage and TLS models, initializes optional coverage and debug contexts, then fills every cache/state field in `FullCx`. `MiscCodegenMethods` delegates function lookup to `callee.rs`, emits exception personality declarations with target-specific names for MSVC and wasm EH, applies CPU/frame-pointer attributes, and declares the C `main` entry point.

Intrinsic declaration is cached by base name and type parameters. Special names such as `memcmp`, `__rust_retag_reg`, and `__rust_retag_mem` are declared as C functions; other names are resolved through LLVM intrinsic lookup.

## Dependencies

The file depends on session/target configuration, codegen SSA traits, target specs, local `abi`, `attributes`, `coverageinfo`, `debuginfo`, `callee`, `llvm_util`, and `builder::gpu_offload` state types.

## Integration Points

All major backend modules accept or store `CodegenCx`. Builders dereference to it, constants use its caches, callee resolution mutates `instances`, coverage uses `coverage_cx`, debug info uses `dbg_cx`, and offload lowering uses `offload_globals` plus `offload_kernel_cache`.

## Risks

Module flags must match LLVM and target expectations; stale version-specific data-layout adjustments can reject valid configurations or permit invalid ones. Per-CGU caches are interior-mutable and must be updated consistently. Exception personality naming controls LLVM EH lowering behavior on MSVC and wasm. Intrinsic signatures must match LLVM versions. Offload and coverage optional contexts should only be accessed when enabled.

## Test/Build Signals

Signals include backend build, target matrix tests for data layout and module flags, sanitizer/CFI/KCFI IR checks, Windows CFG and EH tests, wasm EH tests, Objective-C Darwin tests, intrinsic declaration tests, coverage-enabled CGU tests, and offload IR checks. Mismatched data layout diagnostics are a key early failure signal.
