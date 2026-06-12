# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/syntax_highlighting.rs

## Purpose

This file is the top-level orchestration for semantic syntax highlighting. It defines highlight ranges/configuration, exports HTML helpers, documents the emitted token vocabulary, and coordinates token traversal, macro descent, string/doc injections, filtering, and range flattening.

## Important APIs/data structures

- `HlRange` is the output unit: text range, `Highlight`, and optional binding hash for rainbow highlighting.
- `HighlightConfig` controls strings, comments, punctuation/operator specialization, doc injection, macro bang highlighting, syntactic fallback highlighting, and fixture parsing.
- `highlight(db, config, file_id, range_to_highlight)` is the main entry point.
- `traverse` walks syntax, maintains macro/attribute/body state, asks submodules for token/name highlighting, and inserts ranges into `Highlights`.
- `string_injections`, `descend_token`, and `filter_by_config` are central helpers.

## Control flow

`highlight` attaches the file's edition, determines the syntax root or covering node for the requested range, creates a `Highlights` tree, determines the current crate from semantic scope, and delegates to `traverse`. The traversal preorders nodes/tokens, skips elements outside the requested range, tracks token-tree nesting, attribute/derive contexts, and current body owners for unsafe-operation lookup. Tokens inside possible macro contexts are descended into expansions using a ranker. String-like tokens are first offered to fixture/format/escape injection. Name-like AST nodes go to `highlight::name_like`; ordinary tokens go to `highlight::token`. Accepted highlights are filtered by config and marked with attribute, macro, or proc-macro modifiers before insertion.

## Dependencies

This module depends on HIR semantics, macro metadata, expression-store ownership, unsafe-op queries, syntax walking, AST token/string helpers, `Ranker`, fixture config, and the local submodules `escape`, `format`, `highlight`, `highlights`, `html`, `inject`, and `tags`.

## Integration points

The IDE/LSP semantic-token path consumes `highlight` output. `html::highlight_as_html` uses the same data for debug HTML rendering. `inject::doc_comment` is called on node leave so injected doc highlights override the base doc-comment highlight. `Highlights` normalizes nested and overlapping ranges into flat, non-overlapping spans.

## Risks

Macro descent is intentionally selective because it is expensive; incorrect `in_macro` detection can miss or over-highlight expanded tokens. Range highlighting has multiple FIXME notes around token-tree and attribute state. Unsafe highlighting depends on body ownership and cached unsafe-op sets. Config filtering can mutate tags, such as converting disabled macro-bang punctuation back to macro symbols.

## Test/build signals

The file declares a `#[cfg(test)] mod tests` for the syntax-highlighting feature. Build signals include tight coupling to the `HlTag`/`HlMod` vocabulary and to submodule function signatures used during traversal.
