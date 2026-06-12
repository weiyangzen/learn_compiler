# Research: sources/rust-clippy/clippy_lints/src/matches/try_err.rs

## Purpose
Detects `Err(x)?`-style code after desugaring and suggests explicit `return Err(x.into())`-style returns. The lint makes unconditional error returns more direct than hiding them behind the `?` operator.

## Important APIs/Data Structures
The entry point is `check`. Helpers include `find_return_type`, `result_error_type`, `poll_result_error_type`, and `poll_option_result_error_type`. It uses HIR `ExprKind::Match`, `MatchSource::TryDesugar`, rustc `Ty`, and lang/diagnostic items for `Result`, `Poll`, and `Option`.

## Control Flow
The check identifies a try-desugar match whose scrutinee is `Try::into_result(Err(...))`. It derives the enclosing return type from return expressions in the desugared match arms, determines the correct wrapping prefix/suffix for `Result` or `Poll` return shapes, and emits a suggestion replacing the try expression with an explicit return.

## Dependencies
Uses `clippy_utils` diagnostics, source snippets, and path/type helpers. Rustc HIR desugaring markers and type APIs are essential.

## Integration Points
Called from `matches/mod.rs` when a match source is `TryDesugar`, under the `TRY_ERR` lint.

## Risks
The lint depends on desugared HIR shape, which can change with compiler internals. Return-type reconstruction must preserve wrapper types such as `Poll<Result<...>>`.

## Test/Build Signals
Tests should cover plain `Result`, `Poll<Result>`, `Poll<Option<Result>>`, functions that already return, non-`Err` try expressions, and source snippets requiring `.into()`.
