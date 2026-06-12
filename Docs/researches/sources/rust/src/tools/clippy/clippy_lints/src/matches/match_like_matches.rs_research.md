# Research: sources/rust/src/tools/clippy/clippy_lints/src/matches/match_like_matches.rs

## Purpose
Detects boolean-producing `match` or `if let ... else ...` expressions that can be written with the `matches!` macro.

## Important APIs/Data Structures
Exports `check_if_let` and `check_match`. Helpers include `find_bool_lit` and `is_some_wild`. It uses the parent lints `MATCH_LIKE_MATCHES_MACRO` and `REDUNDANT_PATTERN_MATCHING`.

## Control Flow
For if-let, both branches must be boolean literals with opposite values, and comments are rejected. For match, the first and last arms must return opposite booleans, the last pattern must be wildcard, and middle arms are allowed only if they are unguarded, attribute-free, and return the same boolean as the first arm. The suggestion joins accepted patterns with `|`, includes an optional guard, strips unnecessary borrows from reference scrutinees, and prefixes `!` when the positive match returns false.

## Dependencies
Uses comment detection, lint allowance checks, `higher::has_let_expr` for guard limitations, source snippets, HIR pattern/arm data, type checks for boolean expression output, and `itertools::join`.

## Integration Points
Called from the `matches` lint driver. It coordinates with `REDUNDANT_PATTERN_MATCHING` so `Some(_)` cases can be handled by the more specific lint when enabled.

## Risks
Applicability is `MaybeIncorrect` because cfg-stripped arms can affect source reconstruction. Guards with let expressions are rejected because `matches!` cannot represent them.

## Test/Build Signals
Tests should include if-let and match forms, negated suggestions, multiple positive arms, guards, cfg attributes, comments, redundant Some wildcard interactions, borrow stripping, and non-wild last arms.
