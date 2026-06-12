# Research: sources/rust-clippy/clippy_lints/src/matches/match_like_matches.rs

## Purpose
Detects `match` and `if let .. else` expressions that return opposite boolean literals and can be rewritten with `matches!` or `!matches!`.

## Important APIs/Data Structures
Entry points are `check_if_let` and `check_match`. Helpers include `find_bool_lit` and `is_some_wild`. The module uses HIR `Arm`, `Expr`, `Pat`, guards, borrow expressions, `LitKind::Bool`, and `MatchSource` context supplied by callers.

## Control Flow
For `if let`, it requires boolean result type, comment-free span, and opposite literal bodies. For `match`, it accepts a direct two-arm form or multiple unguarded true arms followed by a wildcard false arm. It joins patterns with `|`, preserves one supported guard, strips redundant borrows, and emits a `matches!` suggestion.

## Dependencies
Uses `clippy_utils` diagnostics, snippet extraction, let-guard detection, wildcard checks, lint allowance checks, and comment detection. Rustc type APIs verify boolean result and reference peeling.

## Integration Points
Called by `matches/mod.rs` under `MATCH_LIKE_MATCHES_MACRO`. It also respects `REDUNDANT_PATTERN_MATCHING` allowance for `Some(_)` cases so overlapping lint families do not fight.

## Risks
`cfg`-stripped arms make applicability only `MaybeIncorrect`. Guards with let expressions cannot be represented by `matches!`, and comments prevent linting.

## Test/Build Signals
Tests should cover `if let`, two-arm matches, multi-arm or-pattern suggestions, negated suggestions, guards, borrowed scrutinees, `Some(_)` lint allowances, comments, and cfg-disabled arms.
