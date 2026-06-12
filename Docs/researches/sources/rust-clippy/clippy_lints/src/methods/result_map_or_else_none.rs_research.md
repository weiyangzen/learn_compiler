# Research: sources/rust-clippy/clippy_lints/src/methods/result_map_or_else_none.rs

## Purpose
Detects `Result::map_or_else(|_| None, Some)` and suggests `ok()`.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`, receiving the whole call, receiver, default closure, and map function. It emits `RESULT_MAP_OR_INTO_OPTION`.

## Control Flow
The check verifies that the receiver type is `Result`, the map argument resolves to the `Some` constructor, and the default closure body peels down to `None`. It then replaces the call with `<recv>.ok()`.

## Dependencies
Uses `is_none_expr`, `peel_blocks`, constructor resolution through `MaybeQPath`, language item matching for `OptionSome`, snippets, and diagnostics.

## Integration Points
The methods dispatcher invokes this for `map_or_else` candidates. The lint shares the same parent lint category as the `map_or(None, Some)` case.

## Risks
Only direct `Some` and closure-returned `None` forms are recognized. More elaborate but equivalent closures are intentionally ignored.

## Test/Build Signals
Tests should cover direct `Some`, block-wrapped `None`, non-`Result` receivers, non-`None` defaults, and generated `ok()` suggestions.
