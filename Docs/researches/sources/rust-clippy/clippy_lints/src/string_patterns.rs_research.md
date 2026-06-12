# Research: sources/rust-clippy/clippy_lints/src/string_patterns.rs

## Purpose
Implements `SINGLE_CHAR_PATTERN` and `MANUAL_PATTERN_CHAR_COMPARISON`. It encourages char literals or char arrays for string pattern methods instead of one-character string literals or closures manually comparing chars.

## Important APIs/Data Structures
`StringPatterns` stores `Msrv`. `PATTERN_METHODS` maps string method names to the argument position containing the pattern. Helper functions include `check_single_char_pattern_lint`, `get_char_span`, and `check_manual_pattern_char_comparison`.

## Control Flow
`check_expr` matches method calls on `&str` receivers whose method name appears in `PATTERN_METHODS`. For the relevant argument, it first attempts to convert a single-character string literal to a char literal. It then recognizes closure predicates over one char parameter that consist of equality comparisons joined with `||`, or a `matches!` expression over char literals, and suggests either a single char or a char array.

## Dependencies
The lint depends on type checking for `&str` and `char`, Clippy source conversion helpers, visitor traversal with `ControlFlow`, macro detection for `matches!`, MSRV checks for char-array pattern support, and eager/lazy evaluation safety helpers.

## Integration Points
The pass is late because it needs adjusted receiver and argument types. It integrates with MSRV `PATTERN_TRAIT_CHAR_ARRAY`, avoiding array suggestions before the pattern trait support exists.

## Risks
Manual comparison detection deliberately rejects complex closures to avoid semantic changes. Unicode single-character strings are intentionally not broadly covered by the string-literal conversion helper for performance/behavior reasons described in the lint docs.

## Test/Build Signals
No inline tests are present. UI tests should cover every method position family, one-character literals, multi-byte characters, closure `||` comparisons, `matches!`, MSRV gating for arrays, and macro expansion exclusions.
