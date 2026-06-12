# Research: sources/rust/src/tools/clippy/clippy_lints/src/regex.rs

## Purpose
Implements `INVALID_REGEX`, `REGEX_CREATION_IN_LOOPS`, and `TRIVIAL_REGEX` for `regex` crate constructors and builders.

## Important APIs/Data Structures
`RegexKind` distinguishes Unicode, Unicode set, bytes, and bytes set regex constructors. `Regex` stores a `DefIdMap<RegexKind>` and a loop stack. Helpers include `lint_syntax_error`, `const_str`, `is_trivial_regex`, `check_set`, and `check_regex`.

## Control Flow
`check_crate` resolves known regex constructor paths. `check_expr` detects constructor calls, reports literal/constant regex creation inside loops, then parses literals or constant strings with `regex_syntax`. Loop expressions push/pop loop context in expression hooks.

## Dependencies
Uses `regex_syntax`, Clippy path lookup, constant evaluation, source text spans, rustc HIR expression/owner data, and diagnostic helpers.

## Integration Points
Depends on Clippy path constants for regex APIs. It handles both `regex` and `regex::bytes` constructors plus regex set arrays.

## Risks
Span conversion for syntax errors requires the literal source to match the parsed string. Trivial-regex advice can be context-dependent because compiled regex reuse may be faster for repeated matching.

## Test/Build Signals
Tests should cover invalid literals, raw/cooked string offsets, constant string regexes, regex sets, bytes regex UTF-8 settings, loop creation, trivial anchors/literals/empty regexes, and path resolution changes.
