# Research: sources/rust/compiler/rustc_ast/src/expand/allocator.rs

## Purpose

`expand/allocator.rs` defines shared allocator-shim metadata used during expansion/codegen coordination for global and default allocators.

## Important APIs and Data Structures

- `AllocatorKind` distinguishes user `#[global_allocator]` from the default allocator implementation.
- `global_fn_name` and `default_fn_name` generate shim symbol names with `__rust_` and `__rdl_` prefixes.
- Constants `ALLOC_ERROR_HANDLER` and `NO_ALLOC_SHIM_IS_UNSTABLE` name special allocator-related symbols.
- `AllocatorTy` describes shim input/output types such as `Layout`, `Ptr`, `ResultPtr`, `Usize`, `Unit`, and `Never`.
- `SpecialAllocatorMethod` marks compiler-known allocator operations.
- `AllocatorMethod` and `AllocatorMethodInput` describe each shim method signature.
- `ALLOCATOR_METHODS` lists `alloc`, `dealloc`, `realloc`, and `alloc_zeroed`.

## Control Flow

There is no dynamic control flow beyond string construction. Consumers iterate `ALLOCATOR_METHODS` to generate or recognize allocator shim functions and use `special` to identify operations with compiler-specific semantics.

## Dependencies

The file depends on `rustc_span` symbols and `sym`, and on `rustc_macros::StableHash` for `AllocatorKind`.

## Integration Points

Expansion and later compiler phases use this metadata to synthesize allocation shims, wire global allocators, and agree on special allocator method names and signatures. The naming helpers ensure generated symbols follow rustc conventions.

## Risks

The method list is a source of truth separate from allocator library attributes, as the FIXME notes; divergence can cause generated shims to mismatch library expectations. Symbol-name prefixes are ABI-sensitive. Adding allocator methods requires keeping codegen and library-side contracts in sync.

## Test and Build Signals

Allocator and `#[global_allocator]` UI/codegen tests should catch signature or naming changes. Build checking confirms symbol constants and method metadata compile, but ABI compatibility needs runtime or codegen-oriented tests.
