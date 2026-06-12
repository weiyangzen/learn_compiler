# Research: sources/rust/compiler/rustc_hir_typeck/src/cast.rs

## Purpose

This file checks Rust `as` cast expressions. It implements the cast validity matrix, pointer metadata rules, coercion-cast handling, cast-specific diagnostics, and lints for trivial and provenance-sensitive casts.

## Important APIs and Data Structures

- `CastCheck` stores the expression, source type, target type, spans, and body id for deferred cast checking.
- `PointerKind` classifies pointer metadata as thin, vtable, length, alias-derived, or param-derived.
- `FnCtxt::pointer_kind` determines pointer metadata kind for sized, slice, string, trait object, struct-tail, tuple-tail, foreign, alias, and param types.
- `CastError` enumerates diagnostic categories such as cast-to-bool, cast-to-char, differing pointer metadata, thin-to-wide casts, integer-to-wide-pointer casts, and non-scalar casts.
- `check_cast` is a public helper, used by Clippy-like consumers, that returns an optional `CastKind` without emitting normal user diagnostics.
- `CastCheck::{new, check, do_check}` build and execute a cast check.
- Helper checks cover pointer-to-pointer, pointer-to-address, address-to-pointer, function-pointer-to-pointer, and array-reference-to-pointer casts.

## Control Flow

`CastCheck::new` records spans and rejects obvious unsized target casts early for better diagnostics. `check` structurally resolves source and target types, rejects unsized targets, skips duplicate work for erroneous types, then first attempts a coercion cast. Successful non-raw-pointer coercion casts are linted as trivial and recorded as coercion casts in typeck results.

If coercion fails, `do_check` converts source and target types into `CastTy` categories and matches the cast matrix. It handles function item reification, reference special cases, C-like enum casts, primitive numeric casts, pointer/integer casts, function pointer casts, and invalid bool/char cases. Pointer checks consult `pointer_kind` to enforce metadata compatibility and reject thin-to-wide or integer-to-wide-pointer casts. Errors are mapped through `report_cast_error`, which emits targeted suggestions and lints.

## Dependencies

The file depends on HIR expressions, `rustc_middle::ty::cast::{CastKind, CastTy}`, type inference/coercion APIs, trait-selection checks for `From` suggestions, lint infrastructure, MIR mutability, spans, diagnostic structs, and local `FnCtxt` helpers.

## Integration Points

Expression type checking creates `CastCheck` instances for cast expressions and runs them after enough type information is available. Typeck results record coercion casts for later stages. Lints integrate with builtin lint names for trivial casts and pointer provenance casts. The public `check_cast` helper provides cast classification to external compiler tools without normal diagnostics.

## Risks

Pointer metadata classification is subtle for tail-unsized structs, tuples, aliases, params, and trait objects. Allowing pointer casts that add auto traits or change metadata would be unsound or misleading. Coercion-cast handling must not erase raw-pointer casts that differ only by regions, or borrow checking can see the wrong operation. Diagnostic suggestions manipulate source spans and can be wrong if precedence or macro expansion contexts are not handled.

## Test/Build Signals

Signals include UI tests for all documented cast categories, invalid bool/char/non-scalar casts, enum cast restrictions, unsized target casts, trait-object pointer metadata mismatches, array-reference-to-pointer casts, provenance lints, and trivial-cast lints. Successful builds verify the public `check_cast` helper still constructs a valid `FnCtxt`.
