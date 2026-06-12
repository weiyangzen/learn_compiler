# Research: sources/rust/compiler/rustc_lint/src/utils.rs

## Purpose

This file contains a shared lint utility for peeling cast-like wrappers from an HIR expression. It returns the innermost expression and records whether the peel crossed `UnsafeCell::raw_get`.

## Important APIs and Data Structures

- `peel_casts`: public crate helper taking `LateContext` and an expression, returning `(&Expr, bool)`.
- The boolean result reports whether an `unsafe_cell_raw_get` diagnostic item occurred in the peeled chain.

## Control Flow

`peel_casts` loops until no more wrapper can be removed. Each iteration peels blocks first, then strips Rust casts (`expr as T`), pointer cast methods (`cast`, `cast_mut`, `cast_const`, const pointer casts), call wrappers (`ptr::from_ref`, `UnsafeCell::raw_get`, `mem::transmute`), and initializer expressions found through `cx.expr_or_init`. If `UnsafeCell::raw_get` is encountered, the flag is set before continuing into its argument.

The loop breaks only when the expression is not any recognized cast/init wrapper and `expr_or_init` does not change the HIR id.

## Dependencies

The helper depends on HIR expression kinds, type-dependent method resolution, qpath resolution, diagnostic item names in `rustc_span::sym`, and `LateContext::expr_or_init`.

## Integration Points

Other lint code can call this helper when it needs to reason about the original value behind a sequence of casts or pointer conversion APIs. The `UnsafeCell::raw_get` flag lets callers preserve aliasing/interior-mutability distinctions after normalizing the expression shape.

## Risks

The helper recognizes only cast forms represented by listed diagnostic items, so new pointer conversion APIs require updates. Because it peels `mem::transmute`, callers must still decide whether removing that wrapper is semantically appropriate for their lint. The function assumes type checking has resolved method and call diagnostic names.

## Test/Build Signals

Tests should exercise nested blocks, `as` casts, pointer cast methods, `ptr::from_ref`, `UnsafeCell::raw_get`, `mem::transmute`, initializer expressions, and mixed chains. Build sensitivity is limited to HIR expression shape, diagnostic item names, and `LateContext` helper APIs.
