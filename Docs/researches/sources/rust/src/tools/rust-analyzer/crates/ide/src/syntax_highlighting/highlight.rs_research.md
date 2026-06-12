# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/syntax_highlighting/highlight.rs

## Purpose

This file computes the `Highlight` value for a single token or name-like AST element. It is the semantic classifier for identifiers, definitions, references, keywords, punctuation, operators, unsafe operations, mutability, library/public/deprecated status, and syntactic fallback cases.

## Important APIs/data structures

- `token` classifies comments, literals, punctuation, keywords, and token-tree identifiers.
- `name_like` dispatches `NameRef`, `Name`, and lifetime nodes.
- `highlight_def` maps `Definition` variants to semantic tags and modifiers.
- `highlight_method_call` and `highlight_method_call_by_name_ref` specialize method calls.
- `highlight_name_by_syntax` and `highlight_name_ref_by_syntax` provide fallback classification when semantic resolution is unavailable.

## Control flow

Token classification first handles doc comments and literal kinds, then delegates punctuation and keyword tokens to specialized functions. Name references prefer method-call resolution, then semantic `NameRefClass` classification. Definitions are highlighted through `highlight_def`, with extra handling for consumed locals and unsafe calls, macros, fields, and statics. Name definitions use `NameClass` and mark declarations. Lifetimes use `IdentClass` and fall back to lifetime-parameter highlighting.

`highlight_def` matches every visible `Definition` category, chooses a symbol tag, adds definition-specific modifiers such as `Associated`, `Static`, `Trait`, `Mutable`, `Reference`, `Callable`, `Const`, `Async`, or `Unsafe`, then applies cross-cutting modifiers for other-crate/library, public, default-library, and deprecated items.

## Dependencies

The file depends on HIR semantic classification and attributes, visibility, associated-item metadata, local type information, callable detection, unsafe-call checks, method resolution, syntax AST shapes, and local tag definitions. It also uses pattern walking to detect unsafe field shorthand/pattern cases.

## Integration points

`syntax_highlighting.rs` calls `token` and `name_like` during traversal. `format.rs` reuses `highlight_def` for resolved format arguments. The returned tags/modifiers must stay consistent with `tags.rs` display names and the feature documentation in the parent module.

## Risks

Many highlights depend on exact syntax ancestry, so grammar changes can silently alter classification. Unsafe highlighting is conservative in places; comments note that target-feature checks are not context-aware. Syntactic fallback guesses kind by parent node or identifier capitalization, which is useful for unresolved code but can be wrong. Consuming-local detection is intentionally narrow and based on parent-kind chains.

## Test/build signals

There are no in-file tests. It is a core dependency of the parent syntax-highlighting test module, and build coverage comes from exhaustive matching over `Definition`, `SymbolKind`, and syntax kinds used by the current parser.
