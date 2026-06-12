# Research: sources/rust/src/tools/clippy/clippy_lints/src/format.rs

## Purpose
Implements `USELESS_FORMAT`, detecting `format!` calls that can be replaced with `String::new()`, a literal `.to_string()`, or string argument `.to_string()`.

## Important APIs/Data Structures
`UselessFormat` stores `FormatArgsStorage`. Helper functions `span_useless_format_empty` and `span_useless_format` emit tailored suggestions.

## Control Flow
`check_expr` finds root `format!` macro calls and retrieves parsed format args. It handles empty format templates, literal-only templates with escaped braces expanded, and single display placeholders with default options where the argument type is `String` or `str`. Newly-created string expressions may be reused directly; otherwise the suggestion calls `.to_string()`.

## Dependencies
Uses Clippy macro utilities, rustc `FormatArgsPiece`, `FormatOptions`, `FormatTrait`, type inspection for `String`/`str`, source snippets, and `Sugg`.

## Integration Points
Runs as a late expression lint and shares the format-args storage populated by macro analysis.

## Risks
Suggestion correctness depends on preserving literal escaping and recognizing when the argument is already an owned string-producing expression.

## Test/Build Signals
Tests should cover `format!()` empty cases, literal strings with escaped braces, `format!("{}", s)` for `String` and `&str`, non-default format options, non-string display args, and macro span retrieval.
