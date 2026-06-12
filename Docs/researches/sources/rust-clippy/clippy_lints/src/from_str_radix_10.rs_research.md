# Research: sources/rust-clippy/clippy_lints/src/from_str_radix_10.rs

## Purpose

`from_str_radix_10.rs` suggests replacing decimal integer `from_str_radix` calls with `str::parse`, which is shorter and idiomatic for radix 10.

## Important APIs/Data Structures

The pass is `FromStrRadix10`. The helper `is_ty_stringish` recognizes `String` and `&str` inputs so borrowed string expressions can be simplified before suggestion generation.

## Control Flow

`check_expr` matches calls to `<primitive integer>::from_str_radix(src, 10)`, verifies the type is a signed or unsigned primitive integer, rejects const contexts, optionally strips a redundant borrow around string-like input, builds a `Sugg` for the source expression, and emits `<src>.parse::<primitive>()`.

## Dependencies

Dependencies include integer literal helpers, const-context detection, `MaybeDef`, `Sugg`, HIR type-relative paths, primitive type resolution, and type checking for string-like sources.

## Integration Points

The lint is a typed expression lint that integrates with Clippy style checks and rustc primitive-type resolution. It intentionally only targets radix 10 and leaves non-decimal parsing alone.

## Risks

Suggestion risk is noted in the source: some expressions may become `(&expr).parse()` even when a simpler form exists. It also cannot apply in const contexts until the needed const trait behavior is available.

## Test/Build Signals

Tests should cover all integer primitive types, borrowed and unborrowed string inputs, const contexts, non-decimal radices, non-integer associated functions named `from_str_radix`, and parenthesized complex expressions.
