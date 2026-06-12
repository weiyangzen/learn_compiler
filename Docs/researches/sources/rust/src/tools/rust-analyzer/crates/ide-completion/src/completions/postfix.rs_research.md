# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/postfix.rs

## Purpose

This file implements postfix completions, where expressions like `expr.if$0`, `expr.match$0`, or `expr.dbg$0` expand into snippets around the receiver expression. It covers built-in postfix snippets, type-sensitive Option/Result/bool/iterator snippets, custom configured postfix snippets, and delegation to format-string postfix completions.

## Important APIs/Data Structures

The main entry point is `complete_postfix(acc, ctx, dot_access)`. It requires a `DotAccess` with both a receiver expression and receiver type.

Important helpers include `get_receiver_text` for mapping expanded syntax back to original source text, `escape_snippet_bits`, `receiver_accessor`, `include_references`, `build_postfix_snippet_builder`, `add_custom_postfix_completions`, `is_in_condition`, and `is_in_value`.

Key external structures include `SnippetCap`, `CompletionItemKind::Snippet`, `CompletionRelevancePostfixMatch`, `TryEnum`, `ImportScope`, `TextEdit`, `BreakableKind`, and `DotAccessKind`.

## Control Flow

`complete_postfix` first checks `enable_postfix_completions`, validates dot-access data, computes receiver text and source replacement range, and requires snippet capability. It adds reference-preserving completions (`ref`, `refm`, `deref`) before expanding the receiver to include surrounding refs, derefs, and nots for consuming snippets.

It then adds custom snippets, generic snippets (`box`, `dbg`, `dbgr`, `call`), `drop` when the receiver implements `Drop`, and `new` when the expected type has a suitable associated `new` function. Type-sensitive logic checks `TryEnum` for Option/Result to generate `let`, `letm`, `match`, `ifl`, `lete`, and `while` forms. Bool or unknown receivers get `if`, `while`, and `not`; iterables get `for`.

It also adds `unsafe`, `const`, format-like completions for string literals, `return`, and `break` when inside breakable blocks or loops. `build_postfix_snippet_builder` computes the source deletion range from receiver start to completion source range end and creates snippet edits with exact or inexact postfix relevance.

## Dependencies

The module depends heavily on syntax AST structure, semantic original-range mapping, HIR type/trait checks, famous definitions, import insertion scope, configured snippets, and formatting helpers. It also imports its sibling `postfix::format_like` module.

## Integration Points

This producer is invoked from dot-access completion. It shares `CompletionConfig` flags for postfix enablement and configured snippets, uses `CompletionContext` expected type and famous definitions, and emits standard completion items into the same accumulator as method/field completions.

Custom postfix snippets integrate with import insertion by requiring a valid `ImportScope`, adding configured imports to the builder, and documenting the generated Rust body.

## Risks

Source-range mapping is high risk, especially in macros, ambiguous float literals like `0.$0`, and multi-line receiver expressions with indentation. Snippet escaping for `$` and backslashes is essential to avoid corrupting literal content. Context classification for conditions versus value positions affects whether snippets are syntactically valid.

Consuming snippets must preserve surrounding references correctly to avoid changing borrow semantics. Option/Result detection and trait checks depend on type inference, so unknown types deliberately get broader suggestions.

## Test/Build Signals

The large embedded test module covers trivial expressions, function calls, if conditions, type filtering, let insertion in blocks and match arms, Option/Result forms, ambiguous float literals, macro contexts, references and nots, if/else value contexts, unsafe/const blocks, custom snippets, format-like strings, mutable reference and deref consuming behavior, snippet dedent, and `new` completion.

Focused validation should run postfix completion tests and related dot-access tests, because failures often appear as incorrect text edits rather than type errors.
