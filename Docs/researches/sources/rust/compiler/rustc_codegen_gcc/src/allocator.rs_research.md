# Research: sources/rust/compiler/rustc_codegen_gcc/src/allocator.rs

## Purpose

`allocator.rs` emits allocator shim functions for crates that need Rust allocation symbols. It creates exported wrapper functions that forward from global allocator symbol names to default allocator symbol names, plus the `__rust_no_alloc_shim_is_unstable` marker.

## Important APIs and Data Structures

- `codegen()` is the unsafe allocator shim entry point.
- `AllocatorMethod` and `AllocatorTy` describe allocator method signatures.
- `create_wrapper_function()` builds a libgccjit function body that optionally calls an extern callee and returns its result.
- `mangle_internal_symbol`, `global_fn_name`, and `default_fn_name` produce rustc-compatible symbol names.

## Control Flow

`codegen()` picks a target-sized `usize` GCC type from target pointer width, maps allocator method inputs and outputs to GCC types, computes source and destination symbol names, and creates wrappers. Each wrapper declares parameters, creates an exported function, optionally declares the hidden extern callee, forwards all parameters, and returns or void-returns as appropriate. The no-alloc-shim marker is emitted as an empty void wrapper.

## Dependencies

The module depends on `gccjit`, rustc allocator metadata, target pointer width, symbol mangling, `TyCtxt`, and backend `GccContext`. Visibility attributes are available under the `master` feature.

## Integration Points

The backend calls this during crate codegen when allocator shims are required. The generated symbols are consumed by crates using `alloc`, global allocators, or default allocator entry points.

## Risks

Incorrect type mapping for `Layout` or pointer-sized values breaks allocator ABI. Unsupported target pointer widths panic. The file has TODOs for unwind table/debug details, so metadata parity with other backends may be incomplete.

## Test and Build Signals

Signals include successful compilation and execution of `alloc_example.rs`, allocator-using std/sysroot tests, and link success without missing or duplicate allocator shim symbols.
