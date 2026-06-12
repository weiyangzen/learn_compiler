# Research: sources/rustc_codegen_gcc/src/allocator.rs

## Purpose
This module emits allocator shim wrapper functions for the GCC backend, bridging rustc's generated global allocator symbols to default allocator symbols.

## Important APIs/Data Structures
The main API is unsafe `codegen(tcx, mods, module_name, methods)`. It iterates `AllocatorMethod` descriptors, maps `AllocatorTy` values to gccjit parameter and return types, and calls `create_wrapper_function`. `create_wrapper_function` emits an exported wrapper, optional extern callee, parameter forwarding, and return handling.

## Control Flow
`codegen` chooses the target pointer-sized integer type from `tcx.sess.target.pointer_width`, creates `i8*`, then expands each allocator method's inputs: `Layout` becomes `(usize, usize)`, `Ptr` becomes `i8*`, and `Usize` becomes `usize`. `ResultPtr` outputs become `i8*`; unit/never outputs become void. For each method it mangles global and default names and emits a wrapper. It also emits the `__rust_no_alloc_shim_is_unstable` wrapper with no callee.

## Dependencies
It depends on gccjit `Context`, `FunctionType`, `Type`, and `ToRValue`; rustc allocator metadata; `TyCtxt`; symbol mangling; the backend `GccContext`; and master-only visibility mapping.

## Integration Points
The backend calls this during crate codegen when allocator shims are required. Generated functions become exported symbols that Rust allocation code can call and that forward to the actual default allocator implementation.

## Risks
Target pointer widths outside 16/32/64 are rejected. Incorrect argument expansion for `Layout` or symbol mangling breaks allocation at link or runtime. The unwind-table branch is a FIXME, so unwind metadata for these wrappers may be incomplete.

## Test/Build Signals
Allocation examples and std tests using `Box`, `Vec`, or global allocation validate this module. Link errors around allocator symbols or runtime allocation crashes are primary failure signals.
