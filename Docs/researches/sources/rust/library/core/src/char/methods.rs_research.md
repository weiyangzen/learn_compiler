# Research: sources/rust/library/core/src/char/methods.rs

## Purpose

`char/methods.rs` defines the inherent methods on the primitive `char`. It covers conversion helpers, digit parsing, escaping, UTF-8/UTF-16 encoding, Unicode property predicates, case mapping, ASCII-specific operations, and raw encoding internals used by libstd.

## Important APIs/Data Structures

- Conversion and decoding methods include `decode_utf16`, `from_u32`, `from_u32_unchecked`, and `from_digit`.
- Digit APIs include `is_digit` and `to_digit`.
- Escape APIs include `escape_unicode`, `escape_debug`, `escape_default`, and crate-private `escape_debug_ext` with `EscapeDebugExtArgs`.
- Encoding APIs include `len_utf8`, `len_utf16`, `encode_utf8`, `encode_utf16`, plus perma-unstable raw helpers `encode_utf8_raw`, `encode_utf8_raw_unchecked`, and `encode_utf16_raw`.
- Unicode predicates include `is_alphabetic`, `is_cased`, `case`, `is_lowercase`, `is_titlecase`, `is_uppercase`, `is_whitespace`, `is_alphanumeric`, `is_control`, `is_grapheme_extended`, `is_case_ignorable`, and `is_numeric`.
- Case mapping methods `to_lowercase`, `to_titlecase`, and `to_uppercase` return iterator wrapper types from `char/mod.rs`.
- ASCII APIs include `is_ascii`, `as_ascii`, unsafe `as_ascii_unchecked`, ASCII case conversion/mutation, equality ignoring ASCII case, and ASCII classification predicates.

## Control Flow

Most conversion methods delegate to `char::convert`. `to_digit` validates radix `2..=36`, then uses arithmetic optimized for ASCII digits and letters; `is_digit` is a thin wrapper over `to_digit`.

Escape methods classify the current char into short backslash escapes, printable characters, or Unicode escape iterators. Debug escaping additionally honors flags for grapheme-extension and quote escaping. `len_utf8` and `len_utf16` compute lengths from scalar numeric ranges. `encode_utf8` writes raw bytes then casts the initialized prefix to `&mut str`; `encode_utf16` writes one or two native-endian code units.

Unicode property methods use fast ASCII or low-range matches before calling generated Unicode table functions from `crate::unicode`. Case mapping delegates to `crate::unicode::conversions` and wraps the resulting `[char; 3]` in the case-mapping iterators.

ASCII methods operate with direct `char` pattern matches or the `ascii::Char` helper. Unsafe `as_ascii_unchecked` asserts the ASCII precondition through UB-check infrastructure before constructing an `ascii::Char`.

## Dependencies

The file imports the parent `char` module, const panic support, slices, unchecked UTF-8 conversion, UB precondition checks, Unicode printable logic, Unicode property/conversion tables, and `crate::ascii`. It depends on constants and iterator types defined in `char/mod.rs`.

## Integration Points

This is the primary implementation file for the `char` primitive's inherent API. `char/mod.rs` defines the public iterator and error types these methods return. `str` and formatting code use debug escaping support, while libstd uses the perma-unstable raw encoding helpers for WTF-8/generalized UTF-8 paths.

## Risks

Encoding raw `u32` values is sensitive: raw UTF-8 intentionally accepts surrogate code points for generalized UTF-8, while public `char::encode_utf8` relies on `char` validity to produce real UTF-8. Buffer length checks must match computed lengths exactly. Unicode property and case mapping behavior depends on generated table correctness and deliberately remains locale-insensitive, which can surprise callers. Unsafe ASCII conversion and raw unchecked encoding require callers to uphold preconditions. Radix validation panics outside `2..=36`.

## Test/Build Signals

The file has many doctests for conversion, digit parsing, escape formatting, encoding buffer panics, Unicode classification, case mapping, locale-insensitive casing examples, ASCII predicates, and const usage. Build signals include Unicode table generation, const-stability gates, unstable feature gates for titlecase, ASCII char, case-ignorable, octal digit classification, and char internals. Runtime tests should cover UTF-8 and UTF-16 boundary values, short buffers, surrogate raw encoding, ASCII fast paths, non-ASCII Unicode table paths, and multi-character case mappings.
