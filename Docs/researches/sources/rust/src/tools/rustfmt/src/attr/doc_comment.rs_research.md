# Research: sources/rust/src/tools/rustfmt/src/attr/doc_comment.rs

## Purpose
This helper formats the string literal contents from `#[doc = "..."]` attributes as sugared doc comments.

## Important APIs/Data Structures
`DocCommentFormatter<'a>` stores a literal string and a `CommentStyle<'a>`. Its `Display` implementation emits the style opener before each line.

## Control Flow
Formatting trims trailing whitespace from the opener, iterates over literal lines, handles the empty literal as a bare opener, and writes each line with or without a trailing newline depending on whether it is the last line.

## Dependencies
It depends on `crate::comment::CommentStyle` and `std::fmt`. Tests use the formatter directly.

## Integration Points
`attr.rs` constructs this formatter when `normalize_doc_attributes` is enabled and a doc attribute has a string value. The resulting doc comment is then passed through normal doc-comment rewriting.

## Risks
The formatter intentionally preserves leading and internal whitespace from the literal, so callers must decide whether additional normalization is appropriate. It assumes the opener returned by `CommentStyle` is the desired prefix after trimming.

## Test/Build Signals
Unit tests cover leading spaces, single-line comments, multi-line comments, and whitespace preservation. Attribute normalization tests in the broader rustfmt suite provide integration coverage.
