# Research: sources/rust-clippy/clippy_lints/src/from_raw_with_void_ptr.rs

## Purpose

`from_raw_with_void_ptr.rs` catches unsafe reconstruction of ownership containers from `*mut c_void` or `*const c_void` raw pointers, where the pointee type is likely wrong.

## Important APIs/Data Structures

The pass is `FromRawWithVoidPtr`. `def_id_matches_type` maps type-relative `from_raw` receivers to `Box`, `Rc`, `Arc`, or `Weak` using lang items and diagnostic names.

## Control Flow

`check_expr` matches calls of the form `Type::from_raw(arg)`, verifies the method segment is `from_raw`, confirms the receiver type is one of the supported ownership containers, then inspects the argument type. If the argument is a raw pointer whose pointee is `c_void`, it emits a help diagnostic to cast to the appropriate pointer type first.

## Dependencies

Dependencies include `is_c_void`, HIR call/path nodes, type-relative path resolution, `MaybeResPath`, diagnostic symbols, and rustc type-kind inspection.

## Integration Points

This lint integrates with Clippy's unsafe/FFI checks and uses typed HIR to distinguish real ownership constructors from similarly named functions.

## Risks

False negatives are possible for wrapper constructors or pointers hidden behind casts inside the argument expression. False positives are limited by requiring resolved container types and raw pointer argument types.

## Test/Build Signals

Tests should cover `Box`, `Rc`, `Arc`, both `Weak` types, non-void raw pointers, casts to concrete pointer types, unrelated `from_raw` functions, and FFI c_void aliases.
