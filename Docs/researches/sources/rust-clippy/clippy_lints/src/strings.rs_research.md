# Research: sources/rust-clippy/clippy_lints/src/strings.rs

## Purpose
Hosts several string-related lints: `STR_TO_STRING`, `STRING_ADD`, `STRING_ADD_ASSIGN`, `STRING_FROM_UTF8_AS_BYTES`, `STRING_LIT_AS_BYTES`, `STRING_SLICE`, and `TRIM_SPLIT_WHITESPACE`. Together they flag less idiomatic string conversions, string concatenation patterns, UTF-8 slicing hazards, avoidable byte conversions, and redundant trimming.

## Important APIs/Data Structures
The file declares four lint passes: `StrToString`, `StringAdd`, `StringLitAsBytes`, and `TrimSplitWhitespace`. Helpers include `is_string`, `is_add`, `MAX_LENGTH_BYTE_STRING_LIT`, and `is_one_of_trim_diagnostic_items`. It uses `SpanlessEq`, `method_calls`, parent-expression lookup, snippet helpers, diagnostic item resolution, and type checks for `String`, `str`, and bytes.

## Control Flow
`StringAdd::check_expr` reports `String + _`, `x = x + y`, and indexing into `str` or `String`. `StringLitAsBytes::check_expr` catches `from_utf8(&s.as_bytes()[range])`, string literal `.as_bytes()`, `include_str!(...).as_bytes()`, and literal `.to_owned()`/`.to_string().into_bytes()` forms. `StrToString::check_expr` rewrites `&str.to_string()` and `ToString::to_string` used as a converter. `TrimSplitWhitespace::check_expr` removes `trim`, `trim_start`, or `trim_end` before `split_whitespace`.

## Dependencies
The lint depends on rustc type checking, diagnostic items for `str` conversion and trim/split methods, language items for `String` and range, source snippets, macro source handling, and Clippy helpers for parent/use nodes and method-call chains.

## Integration Points
It integrates with multiple Clippy lint registrations from one source file. Some suggestions are machine-applicable when type and source-shape constraints are tight; others are plain lints because the right replacement depends on mutability or desired ownership.

## Risks
Byte string suggestions can change type from `&[u8]` to `&[u8; N]`, so the code suppresses match-scrutinee cases and limits literal length. String slicing is intentionally broad and can report valid byte-index slices. `STRING_ADD_ASSIGN` suppression prevents duplicate reports with `STRING_ADD`.

## Test/Build Signals
No inline tests are present. UI tests should cover concatenation, assignment concatenation, UTF-8 indexing, from-utf8/as-bytes ranges, ASCII and non-ASCII literals, `include_str!`, `env!`, function-pointer converter use, and trim-before-split variants.
