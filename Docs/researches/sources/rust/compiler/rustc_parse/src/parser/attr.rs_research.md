# Research: sources/rust/compiler/rustc_parse/src/parser/attr.rs

## Purpose

This file parses Rust attributes and meta items. It handles outer attributes, inner attributes, doc comments as attributes, `unsafe(...)` attribute forms, meta item lists and name-value pairs, and diagnostics for misplaced inner attributes or invalid meta syntax.

## Important APIs and Data Structures

- `InnerAttrPolicy` controls whether inner attributes are permitted or forbidden in the current parse location.
- `InnerAttrForbiddenReason` records context for better diagnostics, including code blocks and inner attributes following outer doc comments or outer attributes.
- `AllowLeadingUnsafe` controls whether `unsafe(...)` is accepted before a meta item path.
- `Parser::parse_outer_attributes` returns an `AttrWrapper`, preserving attributes and the token start position.
- `Parser::parse_attribute` parses `#` or `#!` bracketed attributes.
- `Parser::parse_attr_item` parses the path and arguments inside an attribute.
- `Parser::parse_inner_attributes` parses `#![...]` and inner doc comments after item openings.
- `Parser::parse_meta_item`, `parse_meta_item_kind`, `parse_meta_item_inner`, and `parse_meta_seq_top` implement RFC 1559 meta item grammar.
- `parse_unsuffixed_meta_item_lit` rejects suffixed literals in attributes.

## Control Flow

`parse_outer_attributes` loops over `#[...]` tokens and doc comments before an item. It forbids inner style in this position, with context-aware reasons if an inner attribute follows an outer doc comment or another outer attribute. Outer doc comments are converted to outer doc-comment attributes. Misplaced inner doc comments emit E0753-style diagnostics, may suggest converting to a regular comment, and still recover as outer attributes.

`parse_attribute` collects tokens without nested attributes, consumes `#`, optional `!`, brackets, the inner attribute item, and the closing bracket. It adds a shebang-oriented note when `#!` appears away from the file start without a following bracket. If the parsed style is inner and policy forbids it, it emits `error_on_forbidden_inner_attr`.

`annotate_following_item_if_applicable` uses a snapshot parser to look past attributes and parse the following item. It labels the item that the inner attribute or inner doc comment failed to annotate and may suggest changing inner style to outer style. Snapshot errors are cancelled to avoid duplicate diagnostics.

`parse_attr_item` supports macro metavariable meta sequences, optional leading `unsafe(`, a module-style path, attribute arguments, and a closing `)` for unsafe attributes. Meta item parsing then supports word, list, and `=` name-value forms. `parse_meta_item_inner` first tries a literal, then a meta item, and finally constructs an `InvalidMetaItem` diagnostic with a quote-ident suggestion for patterns like `key = value`.

## Dependencies

- `rustc_ast::{attr, Attribute, AttrItemKind}` constructs attributes and doc-comment attributes.
- `rustc_ast::token::{self, MetaVarKind}` handles doc comments, `#`, `!`, and macro metavariable meta forms.
- `ParserRange` and token collection integrate attribute parsing with lazy token streams.
- `rustc_errors::{Diag, PResult, msg}` and error code imports drive diagnostics.
- Parser helpers include `AttrWrapper`, `ForceCollect`, `FnParseMode`, `PathStyle`, `AllowConstBlockItems`, and `FnContext`.
- `crate::errors` supplies suffixed-literal and invalid-meta diagnostics.

## Integration Points

Attribute parsing feeds almost every item and expression parser through `AttrWrapper`. It is tightly coupled to `attr_wrapper.rs`: outer attributes are intentionally opaque until passed into `collect_tokens`, and inner attributes record parser ranges when token capture is active. It also integrates with item parsing through snapshot diagnostics that call `parse_item_common`.

## Risks

- Attribute token collection is easy to misuse. Taking attributes out of `AttrWrapper` without `collect_tokens` can break cfg expansion or proc-macro token preservation.
- Misplaced inner attribute recovery intentionally emits diagnostics while continuing as an outer attribute; changing recovery could create cascaded parse failures.
- Snapshot parsing for diagnostics must cancel all speculative errors.
- The `unsafe(...)` attribute grammar wraps the path and args; missing close-paren recovery can affect subsequent parsing.
- Meta item literal parsing must preserve the unsuffixed-literal rule for attributes.

## Test and Build Signals

There are no inline tests. Build signals include parser compilation against AST attribute constructors and diagnostic structs. Tests should cover outer and inner attributes, inner doc comments before and after items, invalid shebang-like `#!`, unsafe attribute forms, meta item lists, name-value literals, suffixed literal diagnostics, macro metavariable meta parsing, invalid meta item quote suggestions, and token capture for cfg/proc-macro attributes.
