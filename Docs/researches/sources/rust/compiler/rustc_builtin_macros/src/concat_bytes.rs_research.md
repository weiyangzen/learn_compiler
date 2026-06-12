# Research: sources/rust/compiler/rustc_builtin_macros/src/concat_bytes.rs

## Purpose
Implements `concat_bytes!`, producing a byte string literal from byte literals, byte strings, included bytes, arrays, and repeat expressions.

## Important APIs/Data Structures
- `expand_concat_bytes` is the macro entry point.
- `handle_array_element` validates and extracts a single byte from nested array elements.
- `invalid_type_err` emits targeted diagnostics and suggestions for invalid literal kinds.

## Control flow
The macro parses arguments as expressions, then accumulates bytes. Top-level byte literals and byte strings append directly; arrays iterate through valid byte elements; repeat expressions expand one byte element a literal number of times; `include_bytes!` output is appended. Invalid nested arrays, invalid repeat counts, out-of-range numeric literals, C strings, strings, chars, floats, bools, and non-literals are diagnosed. Successful expansion returns a def-site byte string expression.

## Dependencies
Uses rustc AST literal APIs, `LitIntType`, `UintTy`, `StrStyle`, `report_lit_error`, local diagnostics, and `get_exprs_from_tts`.

## Integration points
Works with parser-produced `ExprKind::IncludedBytes` and with the builtin macro registry for byte-string construction. Diagnostic suggestions depend on source-map snippets.

## Risks
Repeat expansion can produce large vectors. Nested versus top-level literal rules differ, so diagnostics must know `is_nested`. C string handling avoids ambiguous terminal NUL semantics. Returning raw dummy expressions inside `MacEager` is part of error recovery and should be preserved.

## Test/build signals
Tests should include byte strings, bytes, arrays, repeats, `include_bytes!`, out-of-range integers, non-u8 suffixes, invalid nested byte strings/arrays, C string suggestions, and malformed repeat counts.
