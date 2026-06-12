# Research: sources/rustfmt/src/attr/doc_comment.rs

## Purpose
Formats string literal content as sugared Rust doc comments for attribute normalization.

## Important APIs/data structures
Defines `DocCommentFormatter<'a>` with fields `literal: &'a str` and `style: CommentStyle<'a>`. Implements `Display`.

## Control flow
`Display::fmt` obtains the style opener, handles an empty literal by writing just the opener, then prefixes each literal line with the opener while preserving line content and avoiding an extra final newline.

## Dependencies
Depends on `crate::comment::CommentStyle` and `std::fmt`.

## Integration points
Used by `attr.rs` when `normalize_doc_attributes` converts `#[doc = "..."]` or `#![doc = "..."]` into comment syntax before normal doc-comment rewriting.

## Risks
The formatter intentionally preserves literal line whitespace, so trimming decisions are delegated elsewhere. Empty docs become just the opener, which downstream rewriting must handle correctly.

## Test/build signals
Local unit tests cover leading spaces, single-line comments, multi-line comments, and whitespace preservation.
