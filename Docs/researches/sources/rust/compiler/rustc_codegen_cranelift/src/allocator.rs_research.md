# Research: sources/rust/compiler/rustc_codegen_cranelift/src/allocator.rs

## Purpose
This file emits allocator shim functions for cg_clif, adapted from rustc. It creates exported wrapper functions that forward Rust allocator symbols to the selected default allocator symbols and defines the `__rust_no_alloc_shim_is_unstable` marker.

## Important APIs and Data Structures
- `codegen` is the public entry point and returns whether shims were created.
- `codegen_inner` builds signatures and wrapper bodies for each `AllocatorMethod`.
- `AllocatorMethod` and `AllocatorTy` describe allocator function inputs and outputs.
- `create_wrapper_function` from `common.rs` performs the actual wrapper function generation.
- `NO_ALLOC_SHIM_IS_UNSTABLE`, `global_fn_name`, and `default_fn_name` provide canonical allocator symbol names.

## Control Flow
`codegen` asks rustc_codegen_ssa which allocator kind should be emitted. If no allocator codegen is needed, it returns `false`. Otherwise it expands each allocator method into a Cranelift signature using pointer-sized types for `Layout`, `Ptr`, and `Usize`, then creates an exported wrapper to the default allocator implementation. Finally it declares and defines a zero-argument marker function that immediately returns.

## Dependencies
The file depends on rustc allocator metadata, symbol mangling, Cranelift frontend builders, and the module abstraction from the local prelude. It also uses `allocator_kind_for_codegen` and `allocator_shim_contents` from rustc_codegen_ssa.

## Integration Points
The backend driver should call `allocator::codegen` when producing object/module contents. The wrappers integrate with linker-visible allocator symbols and with `common::create_wrapper_function`. JIT support also relies on allocator-related symbols registered in `compiler_builtins.rs`.

## Risks
Allocator signatures are ABI-sensitive. Incorrect expansion of `Layout` into size/align or wrong pointer type selection can cause allocator calls to corrupt memory. Duplicate or incompatible symbol declarations can surface at module declaration time. The marker function must remain exported under the expected mangled symbol.

## Test/Build Signals
Builds using the default/global allocator, custom allocators, `no_std` allocation paths, and crates requiring allocator shims should link and run. Linker errors for allocator symbols or runtime allocation crashes are the main failure signals.
