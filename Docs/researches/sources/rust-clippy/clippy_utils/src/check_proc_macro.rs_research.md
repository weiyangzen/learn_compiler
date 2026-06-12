# Research: sources/rust-clippy/clippy_utils/src/check_proc_macro.rs

## Purpose

`check_proc_macro.rs` helps determine whether HIR/AST nodes likely came from proc-macro output even when their spans look user-written. It protects Clippy lints from reporting on externally generated code.

## Important APIs/Data Structures

- `Pat` describes source-text patterns used at the start and end of a span.
- `WithSearchPat` abstracts nodes that can provide a span and expected search patterns.
- `is_from_proc_macro` returns true when span text does not match the expected syntax pattern.
- `is_span_match` and `is_span_if` validate spans for match and if expressions.
- Search-pattern functions cover literals, paths, expressions, items, impl/trait items, fields, variants, functions, attributes, HIR types, AST types, and trait refs.

## Control Flow

For each supported node, the module derives a conservative start/end pattern from its syntax shape. `span_matches_pat` reads source text for the span, trims common wrappers, and verifies that text begins and ends with the expected patterns. `is_from_proc_macro` negates that match: if the text does not resemble the node, it is treated as proc-macro generated.

## Dependencies

The file depends heavily on rustc AST, HIR, span, session, and type context structures. It also uses rustc symbols, token comment kinds, ABI metadata, and lint contexts.

## Integration Points

Lints can call `is_from_proc_macro` after cheap macro checks such as `in_external_macro`. The `WithSearchPat` implementations let the same API work for many AST/HIR node categories in early and late lint contexts.

## Risks

This is heuristic by design. Missing source text, multi-file spans, macro_rules expansions, or syntax variants with incomplete patterns can produce false positives or false negatives. Because it mirrors many rustc syntax enums, rustc AST/HIR changes require careful updates.

## Test/Build Signals

Tests should include user-written code, proc-macro generated spans, macro_rules spans, attributes, paths, types, loops, closures, and edge cases with parentheses or trailing commas. Build failures are likely when rustc changes node variants or fields.
