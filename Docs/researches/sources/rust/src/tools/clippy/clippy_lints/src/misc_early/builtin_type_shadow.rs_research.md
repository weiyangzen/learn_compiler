# Research: sources/rust/src/tools/clippy/clippy_lints/src/misc_early/builtin_type_shadow.rs

## Purpose
Provides the helper for `BUILTIN_TYPE_SHADOW`, warning when a generic type parameter is named after a primitive Rust type.

## Important APIs/Data Structures
The file exposes `pub(super) fn check(cx, param)`. It examines `rustc_ast::ast::GenericParam`, `GenericParamKind::Type`, and `rustc_hir::PrimTy::from_name`.

## Control Flow
The helper runs on each generic parameter supplied by `misc_early/mod.rs`. If the parameter is a type parameter and its identifier resolves to a primitive type name such as `u32`, it emits a lint at the identifier span.

## Dependencies
Depends on AST generic parameter structures, primitive type name lookup, `EarlyContext`, and `span_lint`.

## Integration Points
Called from `MiscEarlyLints::check_generics`. The lint declaration lives in `misc_early/mod.rs`.

## Risks
This is syntax-level and intentionally simple. It only handles type generics, not lifetimes or const generics, and relies on exact primitive names.

## Test/Build Signals
Tests should cover primitive type names in generic parameter lists across functions, impls, traits, and types, plus non-type generic parameters and similar non-primitive identifiers that should not lint.
