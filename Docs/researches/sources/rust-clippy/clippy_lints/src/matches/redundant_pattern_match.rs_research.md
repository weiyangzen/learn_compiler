# Research: sources/rust-clippy/clippy_lints/src/matches/redundant_pattern_match.rs

## Purpose
Replaces pattern matches over `Option`, `Result`, `Poll`, `IpAddr`, and booleans with predicate methods such as `is_some`, `is_ok`, `is_pending`, `is_ipv4`, or direct boolean expressions.

## Important APIs/Data Structures
Entry points include `check`, `check_if_let`, `check_matches_true`, and `check_match`. Important helpers are `find_if_let_true`, `find_match_true`, `find_method_and_type`, `find_method_sugg_for_if_let`, `found_good_method`, `get_good_method`, and `is_pat_variant`. `Item` abstracts lang items and diagnostic item variants.

## Control Flow
The lint handles `while let`, `if let`, `matches!`, and two-arm `match` forms. It maps recognized variant patterns to predicate method names, verifies boolean arm bodies when needed, preserves or incorporates simple guards, and emits replacement suggestions with warnings when drop order may change.

## Dependencies
Uses `clippy_utils` higher-level HIR extraction, diagnostics, snippets, significant-drop checks, and type helpers. Rustc lang items and diagnostic items resolve standard variants.

## Integration Points
Invoked from `matches/mod.rs` under `REDUNDANT_PATTERN_MATCHING`, and also consulted by `match_like_matches.rs` to avoid duplicate `Some(_)` handling.

## Risks
Changing `if let` or `while let` to predicate methods can change temporary drop order. The code explicitly detects significant-drop cases and notes the behavior change.

## Test/Build Signals
Tests should cover all supported variants, bool matching, `matches!(..., true/false)`, guards, while-let, if-let, two-arm matches, significant-drop scrutinees, and lint allowances.
