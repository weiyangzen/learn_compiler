# Research: sources/rust/src/tools/clippy/clippy_lints/src/casts/as_underscore.rs

## Purpose
This file implements `AS_UNDERSCORE`, warning when an `as _` cast hides the target type.

## Important APIs/data structures
The main function is `pub(super) fn check(cx, expr, ty)`. It inspects the HIR target type for `TyKind::Infer` and asks the resolved expression type whether it is suggestable.

## Control flow
For explicit casts routed from `casts/mod.rs`, the check emits a lint when the target type syntax is `_`. If the resolved type can be rendered safely, it suggests replacing the `_` span with that type; otherwise it emits a help message asking for an explicit type.

## Dependencies
It depends on rustc HIR types, middle `IsSuggestable`, `LateContext`, and Clippy diagnostics.

## Integration points
`casts/mod.rs` calls it for all explicit casts after other cast checks, so it can warn even when the cast is otherwise legal.

## Risks
Some resolved types are not stable or valid as direct source syntax; `is_suggestable` prevents overconfident machine suggestions. The lint is restriction-level and intentionally style/policy oriented.

## Test/build signals
Tests should cover suggestable primitive types, unsuggestable opaque or complex types, pointer casts handled separately, and macro contexts. Build signals include `IsSuggestable` API compatibility.
