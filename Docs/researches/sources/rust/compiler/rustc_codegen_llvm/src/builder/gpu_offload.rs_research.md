# Research: sources/rust/compiler/rustc_codegen_llvm/src/builder/gpu_offload.rs

## Purpose

`builder/gpu_offload.rs` emits LLVM IR support for GPU offloading through the OpenMP target runtime ABI. It declares the runtime functions and ABI structs, registers offload metadata globally, creates per-kernel mapping globals, computes launch dimensions, and wraps a kernel call with host-to-device mapping, target launch, and device-to-host mapping calls.

The code is designed as the LLVM-side half of a Rust offload frontend. It mirrors parts of Clang/OpenMP target lowering while preserving enough metadata to let LLVM's OpenMP optimization pass reason about data movement.

## Important APIs and Data Structures

- `OffloadGlobals` stores kernel-independent runtime declarations: `__tgt_target_kernel`, mapper functions, struct types, and the `ident_t` global.
- `register_offload` emits global constructor registration for `__tgt_register_lib`, runtime initialization, `atexit`, and unregister logic.
- `OffloadKernelDims` stores 3D workgroup/thread arrays plus flattened totals for runtime launch arguments.
- `TgtOffloadEntry` defines the LLVM struct shape for `__tgt_offload_entry` and creates per-kernel entries.
- `KernelArgsTy` defines `struct.__tgt_kernel_arguments` and produces the 13 fields used for a launch.
- `OffloadKernelGlobals` stores per-kernel globals: size table, mapping type tables, and region ID.
- `gen_define_handling` creates or reuses per-kernel metadata globals.
- `gen_call_handling` emits the IR around an individual kernel call.

## Control Flow

`OffloadGlobals::declare` declares common runtime functions and structs, generates the magic `ident_t` global, and adds an `openmp` module flag. `register_offload` is guarded by checking for an existing `__tgt_register_lib` declaration, then emits internal constructor/destructor functions and appends the constructor to `llvm.global_ctors`.

`gen_define_handling` is called per kernel symbol. It uses the offload metadata to split mapping flags into begin, kernel, and end tables, converts static payload sizes directly and dynamic sizes to zero placeholders, emits `.offload_sizes` and `.offload_maptypes.*` arrays, creates the region ID, entry-name rodata, and `llvm_offload_entries` section entry, then caches the result.

`gen_call_handling` works at each call site. It moves the builder insertion point past allocas to allocate local base pointer, pointer, optional size, and kernel argument storage. It then returns to the original block, converts each scalar/pointer argument into values and GEPs acceptable to the runtime, fills arrays, computes dynamic sizes for slices, calls `__tgt_target_data_begin_mapper`, fills `KernelArgsTy`, calls `__tgt_target_kernel`, and finally calls `__tgt_target_data_end_mapper`.

## Dependencies

The file depends on `rustc_middle::ty::offload_meta::{OffloadMetadata, MappingFlags, OffloadSize}`, `rustc_codegen_ssa` builder traits, ABI alignments, `Builder`, `CodegenCx`, `SimpleCx`, LLVM linkage/attributes, and local constant helpers from `common.rs`.

## Integration Points

`context.rs` caches `OffloadGlobals` and per-kernel `OffloadKernelGlobals` in `CodegenCx`. `builder.rs` exposes the instruction builder used here. Offload lowering consumes frontend metadata and emits globals/sections expected by the OpenMP target runtime and LLVM's `openmp-opt` pass.

## Risks

This code is ABI-sensitive: struct field order, alignment, section names, linkages, and magic constants must match the OpenMP runtime. Only selected mapping flags are handled; unknown bits are debug assertions rather than robust diagnostics. Scalar handling currently supports pointer, integer, and common float kinds, with explicit unsupported-type bugs. Dynamic sizes are currently slice-oriented. The code performs insertion-point surgery around allocas, so incorrect block restoration could corrupt IR placement.

## Test/Build Signals

Signals include LLVM verifier success, offload runtime linking, presence of `llvm_offload_entries`, `llvm.global_ctors`, `.offload_sizes.*`, `.offload_maptypes.*`, and `openmp` module flags in emitted IR. Runtime tests should cover static and dynamic slice sizes, scalar and pointer arguments, repeated kernel symbols to verify caching, and host/device transfer directions.
