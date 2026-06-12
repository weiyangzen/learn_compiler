# Research: sources/rust-clippy/clippy_lints/src/casts/as_underscore.rs

## Purpose

`as_underscore.rs` implements `AS_UNDERSCORE`, warning on casts written as `as _`.

## Important APIs/Data Structures

The entry point is `check(cx, expr, ty)`. It examines the HIR target type for `TyKind::Infer(())` and uses `IsSuggestable` on the resolved expression type.

## Control Flow

`check` emits a lint for inferred cast targets. If the resolved target type is suggestable, it replaces the `_` span with that type using machine applicability; otherwise it emits a help message asking for an explicit type.

## Dependencies

Dependencies include Clippy diagnostics, rustc HIR expressions and type syntax, rustc middle suggestability APIs, `Applicability`, and the parent `AS_UNDERSCORE` lint.

## Integration Points

The casts dispatcher invokes this for explicit cast expressions after type checking. It covers all `as _` casts, while `as_pointer_underscore` gives a more specific pointer-target lint.

## Risks

Risks include verbose or unstable type rendering and non-suggestable compiler-internal types. The lint is restriction-level, so explicitness is preferred over concision.

## Test/Build Signals

Build signals are successful compilation against `IsSuggestable`. Tests should cover numeric `as _`, pointer `as _`, non-suggestable target types, explicit target types, and macro-generated casts filtered by the parent pass.
