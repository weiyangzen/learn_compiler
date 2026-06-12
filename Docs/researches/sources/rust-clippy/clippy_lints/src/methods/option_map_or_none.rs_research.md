# Research: sources/rust-clippy/clippy_lints/src/methods/option_map_or_none.rs

## Purpose
Finds `map_or(None, ...)` calls on `Option` and `Result` where simpler combinators are available.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`. `reduce_unit_expression` unwraps closure bodies that are simple expression blocks so suggestion snippets are stable. The lint distinguishes `OPTION_MAP_OR_NONE` from `RESULT_MAP_OR_INTO_OPTION`.

## Control Flow
The check only continues for `Option` or `Result` receivers and requires the default argument to be `None`. For `Option`, it suggests `map` when the mapper is a closure returning `Some(expr)`, otherwise `and_then`. For `Result`, it only lints `map_or(None, Some)` and suggests `ok()`.

## Dependencies
Uses `is_none_expr`, HIR closure/body inspection, constructor resolution via `MaybeQPath`, source snippets, and `OptionSome` language item matching.

## Integration Points
Called by the methods lint dispatcher after recognizing a `map_or` call. It emits the parent module lint constants directly.

## Risks
Suggestion correctness depends on preserving closure syntax and recognizing `Some` constructor paths. Complex closure blocks intentionally do not get the `map` rewrite.

## Test/Build Signals
Useful coverage includes `Option` `and_then` and `map` suggestions, `Result::ok`, non-`None` defaults, and closure bodies with and without braces.
