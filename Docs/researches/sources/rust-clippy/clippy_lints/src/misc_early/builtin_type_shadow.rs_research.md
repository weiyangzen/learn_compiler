# Research: sources/rust-clippy/clippy_lints/src/misc_early/builtin_type_shadow.rs

## Purpose
Implements the helper for the `BUILTIN_TYPE_SHADOW` early lint, warning when a generic type parameter is named like a Rust primitive type.

## Important APIs/Data Structures
The single public-in-module API is `check(cx, param)`. It inspects `rustc_ast::ast::GenericParam` and uses `PrimTy::from_name` to decide whether the parameter identifier shadows a built-in type.

## Control Flow
The caller passes each generic parameter. `check` only proceeds for `GenericParamKind::Type`; if the identifier maps to a primitive type, it emits a span lint on the parameter name with the primitive type's display name.

## Dependencies
This helper depends on AST-level generic parameters, `rustc_hir::PrimTy`, `EarlyContext`, and `span_lint`. It imports the lint static from the parent `misc_early` module.

## Integration Points
`misc_early/mod.rs` invokes this helper from `MiscEarlyLints::check_generics`, so it runs before type checking and shares the combined early lint pass.

## Risks
Because it is syntactic, it only detects direct type generic names and does not consider macro hygiene beyond what the caller filters. Any change in primitive type naming or AST generic representation could require updates.

## Test/Build Signals
Tests should include generic type parameters named `u32`, `bool`, or similar, plus lifetime and const parameters that should not lint. Build signals are primarily AST API and `PrimTy::from_name` compatibility.
