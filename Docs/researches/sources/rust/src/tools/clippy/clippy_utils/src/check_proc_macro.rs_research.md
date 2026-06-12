# Research: sources/rust/src/tools/clippy/clippy_utils/src/check_proc_macro.rs

## Purpose
This module helps detect HIR/AST nodes whose spans likely come from proc-macro-generated code, even when the span superficially points at user source.

## Important APIs/Data Structures
`Pat` represents source-text search patterns (`Str`, `MultiStr`, `OwnedMultiStr`, `Sym`, `Num`, and `Attr`). `WithSearchPat` abstracts over node types that can provide a start/end search pattern and span. Public APIs are `is_from_proc_macro`, `is_span_match`, and `is_span_if`.

## Control Flow
The module derives expected start and end patterns for literals, paths, expressions, items, trait/impl items, fields, variants, functions, attributes, and types. `span_matches_pat` extracts source text for a span, trims wrapper syntax/whitespace, and verifies both boundaries. `is_from_proc_macro` returns true when the node's actual span text does not match the expected pattern.

## Dependencies
It depends heavily on rustc AST, HIR, span, ABI, lint context, and session APIs. Macro-generated `impl_with_search_pat!` blocks implement the trait for many rustc node types.

## Integration Points
Lints can call this after cheaper macro checks to avoid warning on proc-macro output. The module bridges both `LateContext` HIR nodes and `EarlyContext` AST nodes.

## Risks
The approach is heuristic and source-text dependent. Missing source, cross-file spans, complex generated syntax, or incomplete pattern logic can produce false positives or false negatives.

## Test/Build Signals
Tests should include proc-macro output, macro_rules output, normal user syntax for each supported node family, and spans with whitespace, parentheses, and trailing commas.
