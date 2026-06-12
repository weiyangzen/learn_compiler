# Research: sources/rust/src/tools/clippy/clippy_lints/src/matches/match_str_case_mismatch.rs

## Purpose
Detects string-literal match arms whose case is inconsistent with a scrutinee that has been converted to lower or upper case.

## Important APIs/Data Structures
Exports `check(cx, scrutinee, arms)`. `CaseMethod` records the detected case conversion: Unicode lowercase, ASCII lowercase, Unicode uppercase, or ASCII uppercase. `MatchExprVisitor` walks the scrutinee expression to find relevant method calls.

## Control Flow
The checker first requires the scrutinee type to be `&str`. The visitor searches the scrutinee expression for `to_lowercase`, `to_ascii_lowercase`, `to_uppercase`, or `to_ascii_uppercase` applied to `String` or `str`. `verify_case` scans literal string patterns and returns the first one that fails the expected case predicate. `lint` suggests replacing that literal with the corresponding lower/upper transformed string.

## Dependencies
Uses HIR expression visitors, string literal pattern parsing, lang-item/type checks for `String` and `str`, Clippy symbols, and span suggestions.

## Integration Points
Part of the parent match lint module under `MATCH_STR_CASE_MISMATCH`. It depends on the caller to provide the match scrutinee and arms.

## Risks
Only literal string patterns are checked; constants and guards are ignored. Unicode case conversion can change string length or character count, but the suggestion mirrors Rust's case conversion result.

## Test/Build Signals
Tests should include Unicode and ASCII lower/upper conversions, already-correct literals, incorrect literals, non-string scrutinees, constants that should not lint, nested scrutinee method calls, and suggestion escaping.
