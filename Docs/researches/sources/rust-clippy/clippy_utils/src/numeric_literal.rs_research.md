# Research: sources/rust-clippy/clippy_utils/src/numeric_literal.rs

## Purpose
This file parses and reformats Rust numeric literal source text for Clippy suggestions. It preserves radix prefixes, suffixes, fraction and exponent parts, then emits a normalized literal with radix-appropriate underscore grouping.

## Important APIs/data structures
`Radix` classifies binary, octal, decimal, and hexadecimal literals and supplies a suggested group size. `NumericLiteral<'a>` stores borrowed slices for prefix, integer, fraction, exponent, and suffix. Public entry points are `format`, `NumericLiteral::from_lit_kind`, `NumericLiteral::new`, `is_decimal`, and `NumericLiteral::format`.

## Control flow
`from_lit_kind` filters non-numeric or non-source-like literals, strips a leading minus for digit detection, splits off the rustc literal suffix, and delegates to `new`. `new` identifies radix, removes the radix prefix, adjusts a separator underscore before a suffix, and calls `split_digit_parts`. Formatting reconstructs the prefix, groups integer and fractional digits, handles exponent zero specially for float-looking output, and appends suffixes with an underscore.

## Dependencies
The module depends mainly on `rustc_ast::ast::{LitKind, LitIntType, LitFloatType}` for suffix detection and numeric classification. It otherwise uses standard string slicing and iterator helpers.

## Integration points
Lint code can use this module when producing style-preserving suggestions for literal grouping or suffix placement. It expects already-valid literal text from rustc spans and therefore integrates with source-snippet utilities rather than doing full lexical validation itself.

## Risks
Most parsing is byte-slice based and assumes Rust numeric literal grammar. Incorrect caller input, especially malformed literals, unusual whitespace, or non-ASCII content in the wrong place, can produce misleading output. Hexadecimal output may zero-pad the first group, which is intentional for grouped formatting but can surprise callers expecting a minimal spelling.

## Test/build signals
There are no local unit tests in this file. Build coverage comes from Clippy/rustc compiling the utility and from downstream lint tests that compare emitted suggestions involving numeric literals.
