# Research: sources/rust-clippy/clippy_lints/src/casts/as_pointer_underscore.rs

## Purpose

`as_pointer_underscore.rs` implements the focused check for `AS_POINTER_UNDERSCORE`, warning on casts to `*const _` or `*mut _`.

## Important APIs/Data Structures

The entry point is `check(cx, ty_into, cast_to_hir)`. It inspects HIR pointer type syntax and the resolved target type `Ty`.

## Control Flow

`check` matches cast target syntax that is a raw pointer whose pointee type is `_`. It emits a machine-applicable suggestion on the inferred pointee span using the fully resolved pointer type string.

## Dependencies

Dependencies are rustc HIR type nodes, rustc middle `Ty`, Clippy suggestion diagnostics, `Applicability`, and the parent `AS_POINTER_UNDERSCORE` lint.

## Integration Points

This module is dispatched from `Casts::check_expr` after a cast expression has been type-checked and after the general `as_underscore` check.

## Risks

Risks include type display stability and cases where the resolved type string is verbose or less readable than user-written syntax. The check is intentionally restriction-level.

## Test/Build Signals

Build signals are successful compilation with the casts dispatcher. Tests should cover `as *const _`, `as *mut _`, explicit pointer targets, nested pointer types, and macro-expanded casts handled by the parent pass.
