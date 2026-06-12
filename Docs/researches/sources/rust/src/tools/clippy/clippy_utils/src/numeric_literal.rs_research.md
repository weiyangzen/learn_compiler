# Research: sources/rust/src/tools/clippy/clippy_utils/src/numeric_literal.rs

## Purpose
This file parses and reformats Rust numeric literal text for Clippy suggestions. It preserves the literal's radix, prefix, suffix, integer/fraction/exponent pieces, and then emits a consistently grouped spelling using underscores. It is designed around source literals already accepted by rustc, not around validating arbitrary user strings.

## Important APIs/Data Structures
- `Radix` classifies literals as binary, octal, decimal, or hexadecimal and provides `suggest_grouping`, using four-digit groups for binary/hex and three-digit groups for octal/decimal.
- `format(lit, type_suffix, float)` is the small public entry point for formatting an unsuffixed literal plus optional suffix.
- `NumericLiteral<'a>` stores borrowed slices for `prefix`, `integer`, optional `fraction`, optional exponent separator/body, and optional type `suffix`.
- `NumericLiteral::from_lit_kind` adapts `rustc_ast::ast::LitKind` plus source text into a parsed literal, filtering out non-numeric and non-digit-leading inputs.
- `split_suffix` and `lit_suffix_length` recover suffix text from `LitKind::Int` and `LitKind::Float` suffix metadata.

## Control Flow
Parsing starts by stripping a leading minus only for radix detection, then chooses the radix from `0x`, `0b`, or `0o`; decimal literals keep the original text as the digit body. If a suffix is present and the digit body ends in `_`, that separator is excluded from the digits.

For floats, `split_digit_parts` scans the digit body for `.` and `e`/`E`. The exponent separator may include the underscore before the exponent marker, allowing formatting to preserve the spelling boundary. Formatting writes the prefix, groups the integer part, writes and groups the fraction if present, then writes and groups a nonzero exponent. A zero exponent without fraction/suffix is converted to `.0`. Suffixes are written after an inserted underscore, and dangling decimal points are completed with `0`.

## Dependencies
The file depends on `rustc_ast::ast::{LitKind, LitIntType, LitFloatType}` for suffix and numeric-kind information, and on `std::iter::zip` for digit grouping. It does not query HIR, type context, source maps, or the rest of Clippy.

## Integration Points
This utility is used by lints that need machine-applicable numeric literal rewrites while preserving Rust syntax. Callers can use the simple `format` function or the richer `NumericLiteral` API when they need to inspect parsed parts such as radix or suffix.

## Risks
The parser assumes valid Rust numeric literal input and uses byte slicing around ASCII syntax markers; invalid or unexpected strings can produce misleading formatting. Negative non-decimal prefixed literals are not specially split before `split_at(2)`, so callers should rely on `from_lit_kind`/rustc-valid source behavior. Exponent handling is intentionally narrow and treats only decimal float exponent syntax. Hexadecimal integer padding is automatic because `zero_pad` is enabled for hexadecimal integer groups, which can affect visual spelling.

## Test/Build Signals
There are no local unit tests in this file. Confidence comes from compiling Clippy utilities and from downstream Clippy UI tests that exercise lints producing numeric literal suggestions. Useful targeted checks are formatting cases for suffixed integers, floats with exponent underscores, zero exponents, negative literals, and non-ASCII-free digit bodies.
