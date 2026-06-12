# Research: sources/rust/src/tools/clippy/clippy_lints/src/checked_conversions.rs

## Purpose
This file implements `CHECKED_CONVERSIONS`, detecting manual integer bound checks that can be replaced by `TryFrom` or `try_from` style checked conversions.

## Important APIs/data structures
`CheckedConversions { msrv }` is a late lint pass. `Conversion` records candidate expression and type symbols. `ConversionType` categorizes upper-bound, lower-bound, and range-check shapes. Helpers include `read_le_ge`, `check_upper_bound`, `check_lower_bound`, `get_types_from_cast`, `get_implementing_type`, and `int_ty_to_sym`.

## Control flow
`check_expr` looks for comparison and boolean expressions around integer casts and integer min/max constants. The parser recognizes patterns such as comparing a value against `u8::MAX`, `i8::MIN`, or converted limits. Once it identifies a manual check for whether a value fits in a target integer type, it emits a suggestion using checked conversion APIs when the MSRV permits.

## Dependencies
The file depends on rustc HIR binary expressions, paths and type syntax, Clippy MSRV config, expression equality, const-context checks, snippets, symbols for integer types and conversion methods, and diagnostics.

## Integration points
It is a standalone late lint pass configured from `Conf::msrv`, independent from the `casts` module even though it reasons about casts.

## Risks
Pattern recognition must avoid rewriting comparisons that are not actually conversion checks. Signed lower bounds, zero lower bounds, min/max associated constants, and manual casts all need careful direction handling.

## Test/build signals
Tests should cover upper and lower bound checks, signed and unsigned targets, `from` calls, associated constants and legacy max/min methods, const contexts, MSRV gating, and non-equivalent comparisons.
