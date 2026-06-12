# Research: sources/rust-clippy/clippy_lints/src/transmute/transmute_int_to_bool.rs

## Purpose
Implements the helper for `TRANSMUTE_INT_TO_BOOL`. It warns when an `i8` or `u8` is transmuted to `bool`, which can create invalid boolean bit patterns.

## Important APIs/Data Structures
The exported `check` receives source/destination types and the original argument expression. It matches `ty::Int(I8)` or `ty::Uint(U8)` to `ty::Bool`.

## Control Flow
When the type pair matches, it emits a diagnostic on the transmute span and suggests comparing the argument with zero using `!= 0`. It returns `true`; all other type pairs return `false`.

## Dependencies
It depends on rustc type kinds, Clippy suggestion builders, AST binary operator `Ne`, and the parent lint declaration.

## Integration Points
The helper is called from `transmute/mod.rs` after pointer/reference and annotation checks. Its boolean result suppresses later generic cast suggestions.

## Risks
The suggestion has `Unspecified` applicability because the source expression may need parentheses, ownership may matter, and only `i8`/`u8` cases are handled directly.

## Test/Build Signals
No inline tests are present. UI tests should cover `u8`/`i8` to bool, other integer sizes, already-valid bool expressions, and interaction with wrong/useless transmute checks.
