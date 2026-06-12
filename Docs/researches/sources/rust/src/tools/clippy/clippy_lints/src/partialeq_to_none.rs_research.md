# Research: sources/rust/src/tools/clippy/clippy_lints/src/partialeq_to_none.rs

## Purpose

Suggests `Option::is_none()` or `Option::is_some()` instead of comparing an `Option<T>` to literal `None` with `==` or `!=`.

## Important APIs/Data Structures

`PartialeqToNone` is a late lint pass. `check_expr` defines local helpers for identifying Option-typed expressions and literal `Option::None` constructors.

## Control Flow

The pass skips expanded code, filters binary `==`/`!=`, identifies exactly one side as literal None and the other as an Option expression, peels ref operators on the scrutinee, and emits a machine-applicable method-call suggestion.

## Dependencies

Depends on HIR binary expressions, lang item `OptionNone`, diagnostic item `Option`, ref peeling helpers, `Sugg`, and diagnostics.

## Integration Points

Standalone late pass. It integrates with type checking to avoid linting non-Option values named `None` or comparisons with other Option variants.

## Risks

Only literal `None` comparisons are handled. Other comparisons involving `None` and ordering operators are intentionally skipped because they can have `T`-dependent semantics.

## Test/Build Signals

Signals include UI tests for `== None`, `!= None`, reversed operands, references/derefs, macro suppression, and non-Option expressions.
