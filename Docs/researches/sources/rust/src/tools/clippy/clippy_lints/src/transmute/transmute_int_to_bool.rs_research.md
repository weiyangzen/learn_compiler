# Research: sources/rust/src/tools/clippy/clippy_lints/src/transmute/transmute_int_to_bool.rs

## Purpose
Implements the helper check for `TRANSMUTE_INT_TO_BOOL`, warning on transmutes from `i8` or `u8` to `bool`.

## Important APIs/Data Structures
The `check` function receives source/destination types and the transmute argument expression. It uses `Sugg` and `make_binop` to construct `arg != 0`.

## Control Flow
The function matches `(i8 | u8) -> bool`, emits a diagnostic over the transmute call, suggests comparing the argument to zero, and returns `true`. Other type pairs return `false`.

## Dependencies
Depends on parent lint declaration, rustc middle integer/bool types, Clippy suggestion utilities, and diagnostics.

## Integration Points
Called from the transmute dispatcher after pointer/null/reference checks. It handles only byte-sized integer-to-bool cases where invalid bool bit patterns are a direct concern.

## Risks
Only `i8` and `u8` are matched; other integer widths may be caught elsewhere or not at all depending on compiler validity checks. Applicability is unspecified because the exact boolean semantics may be intentional or need different comparison.

## Test/Build Signals
Tests should cover `u8 -> bool`, `i8 -> bool`, other integer widths, non-bool destinations, snippet-heavy arguments, and interaction with missing annotation lint.
