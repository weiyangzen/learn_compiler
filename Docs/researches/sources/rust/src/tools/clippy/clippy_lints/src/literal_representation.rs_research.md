# Research: sources/rust/src/tools/clippy/clippy_lints/src/literal_representation.rs

## Purpose
This file implements early lints for numeric literal readability and representation: decimal literals that would be clearer in hex, inconsistent digit grouping, large digit groups, mistyped suffixes, unreadable long literals, and unusual byte groupings.

## Important APIs/Data Structures
Two passes are defined: `LiteralDigitGrouping` and `DecimalLiteralRepresentation`. `WarningType` maps internal classifications to lint IDs, messages, and suggestion text. The code relies on `NumericLiteral` and `Radix` from Clippy utilities. `UUID_GROUP_LENS` exempts UUID-like hexadecimal grouping.

## Control Flow
`LiteralDigitGrouping::check_expr` parses literal tokens and source text into `NumericLiteral`, first checking for likely suffix typos such as `2_32`. UUID-formatted hex literals are skipped. It computes integer and fractional grouping sizes, validates consistency, group size, and readability thresholds, then emits the classified warning. `DecimalLiteralRepresentation` converts eligible large decimal integer literals to hex and lints only shapes that are powers of two, powers of two minus one, or mostly zero/F patterns.

## Dependencies
Dependencies include rustc AST literals and tokens, early lint context, source text extraction, Clippy numeric literal formatting, configuration for fraction readability and decimal threshold, and diagnostic suggestions.

## Integration Points
`lib.rs` registers both `LiteralDigitGrouping::new(conf)` and `DecimalLiteralRepresentation::new(conf)` as early passes. Early placement preserves original literal spelling before semantic lowering loses grouping detail.

## Risks
Literal parsing is source-text sensitive. Suggestions for suffix typos and alternate hex formatting are maybe-incorrect because user intent can differ. Fraction readability is configurable, and UUID-like grouping is explicitly exempt to avoid noisy warnings.

## Test/Build Signals
Tests should cover decimal/hex/binary/octal literals, suffix typo candidates, floats with fractions/exponents, UUID-like literals, macro expansions, configured thresholds, grouping consistency, and decimal-to-hex suggestion patterns. Build signals are correct token-literal parsing and formatting.
