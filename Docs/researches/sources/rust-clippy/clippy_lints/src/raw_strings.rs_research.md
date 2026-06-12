# Research: sources/rust-clippy/clippy_lints/src/raw_strings.rs

## Purpose
This file implements `NEEDLESS_RAW_STRINGS` and `NEEDLESS_RAW_STRING_HASHES`. It detects raw string, byte string, C string, and raw format-args literals that could be plain literals or could use fewer `#` delimiters.

## Important APIs/Data Structures
`RawStrings` stores `allow_one_hash_in_raw_strings`. `check_raw_string` performs the main analysis, and `hash_spans` calculates the exact start/end hash spans to remove.

## Control Flow
As an `EarlyLintPass`, `check_expr` inspects AST literals and format args before HIR lowering. For literals without backslashes or quotes, it suggests removing raw syntax. If that lint is allowed or not emitted, it scans literal content for quote-plus-hash sequences to compute the minimum required raw delimiter count and emits a multipart hash-removal suggestion when possible.

## Dependencies
The file depends on `clippy_config::Conf`, early lint context APIs, AST literal kinds, source snippets, `SpanRangeExt`, byte positions, and diagnostic multipart suggestions.

## Integration Points
The pass is registered as `RawStrings => [NEEDLESS_RAW_STRINGS, NEEDLESS_RAW_STRING_HASHES]` and reads the Clippy configuration field `allow_one_hash_in_raw_strings`.

## Risks
Precise byte-span arithmetic is central: malformed spans would produce incorrect multipart suggestions. Format-args raw strings are parsed from source text, so external macro spans and prefix checks are filtered to keep suggestions local and literal.

## Test/Build Signals
Tests should cover `r`, `br`, `cr`, raw format strings, no-hash strings, strings ending in hashes, quote/hash combinations requiring delimiters, config allowing one hash, and macro-generated literals. Build signals include AST literal-kind changes.
