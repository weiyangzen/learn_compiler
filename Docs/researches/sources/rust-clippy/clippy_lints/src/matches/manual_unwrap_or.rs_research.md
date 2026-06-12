# Research: sources/rust-clippy/clippy_lints/src/matches/manual_unwrap_or.rs

## Purpose
Recognizes `match` or `if let` forms that manually implement `Option::unwrap_or`, `Result::unwrap_or`, or default-oriented variants. It suggests simpler combinators when one branch returns the bound successful value and the other returns a fallback expression.

## Important APIs/Data Structures
Important functions include `check_match`, `check_if_let`, `get_some`, `get_none`, `get_some_and_none_bodies`, and fallback/default analysis helpers. It uses HIR `Arm`, `Expr`, `Pat`, `HirId`, `LangItem`, and type APIs for `Copy`, trait implementation, generic arguments, and const evaluation.

## Control Flow
The lint finds a `Some`/`Ok` binding arm and a `None`/`Err` fallback arm, confirms the bound local is returned from the success branch, then decides between `unwrap_or`, `unwrap_or_else`, or default-specific suggestions. It checks usage after the expression, copy semantics, type certainty, and whether default-equivalent fallback expressions qualify.

## Dependencies
Relies on `clippy_utils` diagnostics, snippets, const evaluation, type utilities, usage analysis, lint allowance checks, and default-equivalence helpers. It depends heavily on rustc HIR and type checking results.

## Integration Points
Integrated through `MANUAL_UNWRAP_OR` and `MANUAL_UNWRAP_OR_DEFAULT` in `matches/mod.rs`. It overlaps conceptually with `manual_utils.rs`, which supplies reusable option-pattern parsing for other manual combinator lints.

## Risks
The main risks are evaluation order changes, moved values, and fallback expressions with side effects. The implementation mitigates these with copy/usage/type checks and lower applicability when source comments make replacement less certain.

## Test/Build Signals
Tests should cover `Option`, `Result`, defaults, borrowed bindings, fallback side effects, non-`Copy` values, macro/comment spans, and lint-allowed subexpressions. Build sensitivity is high around rustc HIR pattern and generic argument APIs.
