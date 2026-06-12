# Research: sources/rust/src/tools/rustfmt/src/attr.rs

## Purpose
This module formats Rust attributes, meta items, derive lists, and leading doc comments while preserving comments, skip directives, and syntactic attribute style.

## Important APIs/Data Structures
Important functions include `get_attrs_from_stmt`, `get_span_without_attrs`, `filter_inline_attrs`, `format_derive`, `rewrite_initial_doc_comments`, and `attr_prefix`. It implements `Rewrite` for `ast::MetaItemInner`, `ast::MetaItem`, `ast::Attribute`, and slices of attributes. `MetaVisitor` provides a traversal trait over meta item trees.

## Control Flow
Attribute slice rewriting loops through groups: initial sugared doc comments are rewritten together, adjacent derives may be merged through list formatting, and remaining attributes are formatted one at a time. Missing comments between attributes are recovered from source spans. Individual attributes preserve raw snippets when skipped, when containing comments, or when meta rewriting fails.

## Dependencies
It depends on rustc AST/span types, config/list formatting modules, literal/path rewriting, comment rewriting, shape calculations, source-map span utilities, and tracing.

## Integration Points
This module is used wherever items, statements, and expressions need attribute emission. `doc_comment.rs` provides normalization for `#[doc = "..."]` attributes when enabled.

## Risks
Attributes are syntactically delicate: derive merging, unsafe attributes, doc normalization, and recovered comments can change semantics if spans are misread. The code intentionally falls back to original snippets in ambiguous cases.

## Test/Build Signals
Rustfmt fixture tests covering attributes, derives, doc comments, skip attributes, and unsafe attributes are the main signals. Compiler AST changes are a major compatibility signal.
