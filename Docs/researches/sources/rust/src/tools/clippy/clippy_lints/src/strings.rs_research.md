# Research: sources/rust/src/tools/clippy/clippy_lints/src/strings.rs

## Purpose

Collects several string-related lints: `STR_TO_STRING`, `STRING_ADD`, `STRING_ADD_ASSIGN`, `STRING_FROM_UTF8_AS_BYTES`, `STRING_LIT_AS_BYTES`, `STRING_SLICE`, and `TRIM_SPLIT_WHITESPACE`.

## Important APIs/Data Structures

The file defines separate lint passes: `StrToString`, `StringAdd`, `StringLitAsBytes`, and `TrimSplitWhitespace`. Helpers include `is_string`, `is_add`, `is_one_of_trim_diagnostic_items`, byte-string length limits, source snippet helpers, spanless equality, method-call decomposition, and parent-expression lookup.

## Control Flow

`StringAdd` detects `String + _`, `x = x + y`, and indexing into `str`/`String`. `StringLitAsBytes` detects `str::from_utf8(&s.as_bytes()[range])`, `'ascii'.as_bytes()`-style literals, `include_str!(...).as_bytes()`, and string literals converted with `.to_string().into_bytes()`. `StrToString` detects `&str.to_string()` and `ToString::to_string` used as a converter. `TrimSplitWhitespace` removes redundant `trim`, `trim_start`, or `trim_end` before `split_whitespace`.

## Dependencies

Depends on HIR expression analysis, type checking, diagnostic items for string/UTF-8 APIs, source snippets, applicability, lang items for `String` and `Range`, and parent/use-site inspection.

## Integration Points

These passes integrate with Clippy's lint registry as independent passes even though they share one file. They touch common Rust string idioms and rustfix suggestions, including macro-aware `include_str` to `include_bytes` rewrites.

## Risks

Type differences between `b"..."` and `.as_bytes()` are explicitly acknowledged; the code suppresses match scrutinee cases. String indexing can be intentional but remains a restriction lint. `from_utf8` suggestions may wrap in `Some` and are sensitive to original context.

## Test/Build Signals

Tests should cover every lint declaration, macro and external expansion handling, ASCII length limits, `env!` suppression, match scrutinee suppression, fully qualified `ToString::to_string`, trim variants, and rustfix correctness.
