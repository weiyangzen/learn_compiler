# Research: sources/rust/compiler/rustc_builtin_macros/src/global_allocator.rs

## Purpose
This file implements expansion of the built-in `#[global_allocator]` attribute. It validates that the annotated item is a static allocator and emits wrapper functions with compiler-internal allocation attributes that forward to the allocator's `GlobalAlloc` methods.

## Important APIs/data structures
The entry point is `expand`. `AllocFnFactory` builds generated function statements for every `ALLOCATOR_METHODS` entry from `rustc_ast::expand::allocator`. It uses `AllocatorMethod`, `AllocatorMethodInput`, and `AllocatorTy` to construct parameters, return types, calls, and attributes.

## Control flow
`expand` validates the attribute syntax, accepts either item or item-statement statics, rejects non-statics, rejects `#[thread_local]`, and creates an anonymous `const _: ()` containing generated allocator method functions. `AllocFnFactory::allocator_fn` builds an unsafe function with a compiler-recognized symbol name and body calling `GlobalAlloc::<method>(&GLOBAL, ...)`. Layout inputs are split into size and alignment ABI parameters and reconstructed with `Layout::from_size_alignment_unchecked`.

## Dependencies
This module depends on allocator metadata from `rustc_ast::expand::allocator`, AST constructors from `ExtCtxt`, diagnostics from `crate::errors`, and `crate::util::check_builtin_macro_attribute`. It uses internal attributes such as `rustc_allocator`, `rustc_deallocator`, `rustc_reallocator`, and `rustc_allocator_zeroed`.

## Integration points
`lib.rs` registers `global_allocator` as a legacy attribute. Generated wrapper symbols are consumed by later compiler/codegen phases as allocation entry points. The generated functions call into `std/core::alloc::GlobalAlloc` through `cx.std_path`, so they depend on standard library path injection and allocator trait availability.

## Risks
The wrapper ABI is tightly coupled to `ALLOCATOR_METHODS` and compiler expectations for allocator symbols. Adding allocator methods with multiple `Layout` inputs would currently create duplicate parameter names. Incorrect generated attributes or symbol names would break global allocation linkage.

## Test/build signals
No in-file tests exist. UI/codegen tests for `#[global_allocator]`, allocator linkage, non-static targets, and `#[thread_local]` rejection are the important signals. Crate compilation validates that allocator metadata variants are exhaustively handled.
