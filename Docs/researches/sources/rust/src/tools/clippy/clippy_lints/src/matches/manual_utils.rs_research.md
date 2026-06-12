# Research: sources/rust/src/tools/clippy/clippy_lints/src/matches/manual_utils.rs

## Purpose
Provides shared parsing and suggestion construction for manual `Option::map` and `Option::filter` lints.

## Important APIs/Data Structures
The central function is generic `check_with`, parameterized by a callback that extracts the `Some` expression. Data structures include `SuggInfo`, `OptionPat`, and `SomeExpr`. Helpers include `can_pass_as_func`, `try_parse_pattern`, and `is_none_arm_body`.

## Control Flow
`check_with` first verifies both scrutinee and whole expression are `Option`. It parses the then/else patterns into Some/None/wild shapes, identifies the Some pattern and None body, rejects top-level or-patterns, and calls the extractor. It then suppresses unit-return map cases owned by `OPTION_MAP_UNIT_FN` and coercion-sensitive cases. Reference counts and explicit ref bindings determine `.as_ref()` or `.as_mut()`. Capture analysis prevents closure moves from conflicting with borrowed scrutinees. Finally, it produces a closure or function argument snippet.

## Dependencies
Uses type reference peeling, Option pattern helpers, `can_move_expr_to_closure`, coercion checks, lint-allow queries, `MATCH_AS_REF` coordination, function safety checks, source snippets, and Rust precedence data.

## Integration Points
This module is used by `manual_map` and `manual_filter`. It is the safety layer that keeps those lints from conflicting with `map_unit_fn` and `match_as_ref`.

## Risks
Borrow/capture checking is conservative and only handles simple local/field scrutinees. Some valid refutable or complex patterns cannot become closures and are rejected.

## Test/Build Signals
Tests should cover all `OptionPat` combinations, refs and mut refs, capture conflicts, function-passing optimization, unsafe expressions, unit expression suppression, coercion contexts, else-if bracing, and lint allow interactions.
