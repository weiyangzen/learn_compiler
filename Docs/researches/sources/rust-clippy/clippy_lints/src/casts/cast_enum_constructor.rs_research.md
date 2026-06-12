# Research: sources/rust-clippy/clippy_lints/src/casts/cast_enum_constructor.rs

## Purpose

`cast_enum_constructor.rs` implements `CAST_ENUM_CONSTRUCTOR`, warning when an enum tuple variant constructor function is cast to an integer.

## Important APIs/Data Structures

The entry point is `check(cx, expr, cast_expr, cast_from)`. It looks for source type `FnDef`, path expressions, and `Res::Def(DefKind::Ctor(CtorOf::Variant, CtorKind::Fn), _)`.

## Control Flow

`check` only emits when the cast operand resolves to a tuple variant constructor function. It reports the full cast span without offering a rewrite, because the intended code may be a discriminant cast or a function pointer cast.

## Dependencies

Dependencies include Clippy diagnostics, rustc HIR expression/path resolution, constructor kind enums, type APIs, and the parent lint constant.

## Integration Points

This module is dispatched from `Casts::check_expr` for numeric-target casts, after type information for the operand is available.

## Risks

Risks are low but intent is ambiguous. Unit variants and actual enum values are not matched; only tuple constructors as function items are warned.

## Test/Build Signals

Build signals are successful resolution against rustc `CtorKind` and `DefKind`. Tests should cover tuple variants, unit variants, struct constructors, function item casts, and numeric/non-numeric targets.
