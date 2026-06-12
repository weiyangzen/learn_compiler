# Research: sources/rust/src/tools/clippy/clippy_lints/src/manual_ignore_case_cmp.rs

## Purpose
Finds equality or inequality comparisons that manually normalize ASCII case with `to_ascii_lowercase` or `to_ascii_uppercase`, and suggests `eq_ignore_ascii_case`.

## Important APIs/Data Structures
The lint is `MANUAL_IGNORE_CASE_CMP` in `ManualIgnoreCaseCmp`. `MatchType` distinguishes a case-converted expression from a literal. `get_ascii_type` recognizes method calls and literals, while `needs_ref_to_cmp` identifies `char`, `u8`, `Vec`, and `String` cases needing an added reference in the suggestion.

## Control Flow
`check_expr` looks for `==` or `!=`. Both sides must be recognized as either compatible ASCII case conversions or one conversion plus one literal. Matching lower/lower or upper/upper conversions are accepted; mixed lower/upper conversions are not. The suggestion preserves inequality by prepending `!` and emits `left.eq_ignore_ascii_case(right)`.

## Dependencies
Uses HIR binary/method/literal nodes, `rustc_ast::LitKind`, type inspection via `LateContext`, language and diagnostic items, and `snippet_with_context` for source-preserving replacements.

## Integration Points
This is a direct expression lint in the late lint pipeline. It coordinates with Rust type data to avoid suggesting invalid receiver or argument forms and uses Clippy diagnostics for a verbose span suggestion.

## Risks
It is ASCII-only and intentionally tied to `to_ascii_*` methods. Literal handling is simple, and the dereference/reference decision must stay aligned with `eq_ignore_ascii_case` receiver and argument implementations for supported types.

## Test/Build Signals
Tests should include string, byte, char, `Vec<u8>`, `String`, `OsStr`/`OsString`, literal comparisons, `!=`, mixed lower/upper non-lints, and source snippets requiring parentheses or references.
