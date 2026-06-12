# Research: sources/rustfmt/src/attr.rs

## Purpose
Formats Rust attributes, meta items, derive lists, and initial doc comments for rustfmt.

## Important APIs/data structures
Exports helpers `get_attrs_from_stmt`, `get_span_without_attrs`, `filter_inline_attrs`, and trait `MetaVisitor`. Implements `Rewrite` for `ast::MetaItemInner`, `ast::MetaItem`, `ast::Attribute`, and `[ast::Attribute]`.

## Control flow
Attribute slice rewriting loops through groups, first rewriting initial doc comments, then optionally merging adjacent derives, then formatting regular attributes one at a time while recovering comments between attributes. Individual attributes either preserve skipped/comment-containing snippets, normalize doc attributes, or rewrite meta item structure.

## Dependencies
Uses rustc AST/span types and rustfmt modules for comments, config, expressions, lists, overflow, paths, rewrite context, shapes, source snippets, and utility spans.

## Integration points
Called by item/expression formatting code whenever attributes need rewriting. `closures.rs` uses `get_attrs_from_stmt` to decide whether closure body blocks can be removed.

## Risks
Comment recovery and grouping are span-sensitive and can preserve snippets instead of formatting when comments or skipped attributes appear. Derive merging depends on config and can fail as an unknown rewrite error. The read source contains a duplicated function signature line near `rewrite_initial_doc_comments`, which would be a compile hazard if present in the active checkout.

## Test/build signals
Doc comment formatting is tested in the submodule. Broader attribute behavior is likely covered by rustfmt formatting tests outside this file list; build success is an important signal because this file implements multiple core `Rewrite` traits.
