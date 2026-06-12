# Research: sources/rust/src/tools/clippy/clippy_lints/src/matches/try_err.rs

## Purpose
Finds `Err(x)?` and related try-desugared forms that immediately return an error and suggests explicit `return Err(...)` style code.

## Important APIs/Data Structures
Exports `check`; helpers include `find_return_type`, `result_error_type`, `poll_result_error_type`, and `poll_option_result_error_type` to classify enclosing return types.

## Control Flow
When the dispatcher sees `MatchSource::TryDesugar`, the checker verifies that the try operand is a `Result::Err`, derives the enclosing function or async poll result error type, checks conversion needs, and emits a suggestion replacing hidden try control flow with explicit return syntax.

## Dependencies
Uses `clippy_utils` parent/source/type helpers, `MaybeDef`/`MaybeQPath`, lang items for `Result`, rustc type inspection, and hygiene utilities for desugared spans.

## Integration Points
Only runs on compiler try desugaring matches, making it tightly coupled to rustc's lowering of the `?` operator. It complements result-pattern lints by targeting expression-level error returns.

## Risks
Return type inference around `Poll<Result<...>>` and `Poll<Option<Result<...>>>` is subtle. Suggestions must account for `From` conversions and async/poll contexts.

## Test/Build Signals
UI coverage should include plain `Result`, `Poll<Result>`, `Poll<Option<Result>>`, incompatible error types, macro contexts, and span hygiene for the replacement.
