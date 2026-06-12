# Research: sources/rust/src/tools/clippy/clippy_lints/src/casts/cast_enum_constructor.rs

## Purpose
This file implements `CAST_ENUM_CONSTRUCTOR`, warning when an enum tuple variant constructor function is cast to an integer.

## Important APIs/data structures
`check(cx, expr, cast_expr, cast_from)` inspects whether the source type is a function definition and whether the path resolves to `DefKind::Ctor(CtorOf::Variant, CtorKind::Fn)`.

## Control flow
When `casts/mod.rs` handles a cast to a numeric type, this check receives the source expression and type. It only emits when the source expression is a path to a tuple-variant constructor, distinguishing it from ordinary functions and C-like enum values.

## Dependencies
It depends on rustc HIR path resolution, constructor kinds, middle `Ty`, `LateContext`, and Clippy diagnostics.

## Integration points
The lint ID is declared in `casts/mod.rs`; this module supplies the focused semantic check in the numeric-cast branch.

## Risks
The main false-positive risk is confusing variant constructors with valid function pointer casts, so the resolution check is strict. It does not suggest a replacement because intent is ambiguous.

## Test/build signals
Tests should cover tuple variants, unit variants, struct constructors, ordinary functions, and C-like enum value casts. Build signals include stable rustc constructor-kind APIs.
