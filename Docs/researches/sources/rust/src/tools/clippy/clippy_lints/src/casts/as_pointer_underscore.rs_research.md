# Research: sources/rust/src/tools/clippy/clippy_lints/src/casts/as_pointer_underscore.rs

## Purpose
This file implements the check behind `AS_POINTER_UNDERSCORE`, warning on raw pointer casts like `as *const _` or `as *mut _` where the pointee type is inferred.

## Important APIs/data structures
The only public API is `pub fn check(cx, ty_into, cast_to_hir)`. It inspects `rustc_hir::TyKind::Ptr` and nested `TyKind::Infer` and uses the resolved `Ty` for the replacement text.

## Control flow
When `casts/mod.rs` sees an `ExprKind::Cast`, it passes the resolved target type and HIR target type here. If the target is a raw pointer with inferred pointee type, the check emits a machine-applicable suggestion replacing `_` with the resolved pointer type string.

## Dependencies
The file depends on rustc HIR type syntax, middle `Ty`, `LateContext`, and Clippy diagnostics.

## Integration points
It is called near the end of `Casts::check_expr`, after more semantic cast checks have run. The lint ID is declared and registered in `casts/mod.rs`.

## Risks
The suggestion relies on `Ty::to_string()` being suitable source text. It intentionally only handles inferred pointee syntax and does not reason about whether the cast itself is sound.

## Test/build signals
Tests should cover `*const _`, `*mut _`, explicit pointee casts, and casts inside broader expressions. Build signals are compatibility with HIR pointer type shape.
