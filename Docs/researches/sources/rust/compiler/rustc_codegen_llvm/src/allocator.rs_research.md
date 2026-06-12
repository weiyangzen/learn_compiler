# Research: sources/rust/compiler/rustc_codegen_llvm/src/allocator.rs

## Purpose

`allocator.rs` generates LLVM wrapper functions for Rust global allocator shims. It maps allocator method metadata from rustc_ast into LLVM declarations and small forwarding bodies, including the special no-alloc-shim instability symbol.

## Important APIs/Data Structures

Important APIs are unsafe `codegen(tcx, cx, module_name, methods)` and `create_wrapper_function`. Data structures include `AllocatorMethod`, `AllocatorTy`, `SpecialAllocatorMethod`, `CodegenFnAttrs`, LLVM `Type`/`Value`, and `SimpleCx`/`SBuilder` helpers.

## Control Flow

`codegen` chooses the target `usize` LLVM type, expands each allocator method's logical inputs into concrete LLVM parameters, determines output and noreturn status, mangles global/default allocator names, marks special allocator/deallocator/reallocator attributes, and delegates to `create_wrapper_function`. The wrapper declares the exported shim, applies attributes, creates an entry block, optionally declares and tail-calls the hidden default allocator, returns the call result or void, and emits debuginfo compile unit metadata when enabled.

## Dependencies

Dependencies include rustc allocator metadata, codegen function attributes, target pointer width, debug-info config, symbol mangling, local LLVM declaration/building utilities, LLVM attribute helpers, and debuginfo metadata builders.

## Integration Points

This file integrates allocator shim generation into the LLVM backend's extra backend methods. The generated symbols are consumed by Rust crates that use the global allocator interface and by the runtime allocation path.

## Risks

Risks include wrong pointer-width selection, invalid allocator argument expansion, missing noreturn/convergent/allocator attributes, incorrect visibility on default shims, and debug-info finalization issues. GPU targets receive conservative convergent attributes, which is important but broad.

## Test/Build Signals

Signals include compiler builds with allocator shims, crates using custom or default global allocators, no-alloc-shim tests, LLVM verifier success, and debuginfo-enabled builds that still produce valid modules.
