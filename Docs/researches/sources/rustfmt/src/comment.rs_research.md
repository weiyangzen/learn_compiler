# Research: sources/rustfmt/src/comment.rs

## Purpose
`comment.rs` owns rustfmt's comment-aware text handling. It rewrites normal comments, doc comments, and recovered "missing" comments; preserves or normalizes comment delimiters; wraps comment text; optionally formats Rust code blocks inside doc comments; and provides lexer-like iterators that distinguish code, strings, and comments.

## Important APIs/data structures
`CommentStyle` classifies `//`, `///`, `//!`, `/* */`, `/** */`, `/*! */`, and custom line comments, exposing opener, closer, and per-line prefix strings. Public helpers include `comment_style`, `rewrite_doc_comment`, `rewrite_comment`, `rewrite_missing_comment`, `recover_missing_comment_in_span`, `recover_comment_removed`, `filter_normal_code`, `contains_comment`, and `find_comment_end`.

`CommentRewrite` is the internal state machine for rebuilding comment text. It tracks result buffers, code block buffers, markdown itemized blocks, current wrapping shape, indentation, and comment syntax. `ItemizedBlock` recognizes a conservative subset of CommonMark bullets, block quotes, and one/two-digit ordered list markers. `CodeBlockAttribute` decides whether fenced doc-comment code should be treated as Rust.

`CharClasses`, `LineClasses`, `CommentCodeSlices`, and `UngroupedCommentCodeSlices` classify source into `FullCodeCharKind` and `CodeCharKind` while respecting string literals, raw strings, character literals, line comments, nested block comments, and strings inside comments. `FindUncommented` uses this classification to search outside comments.

## Control flow
`rewrite_comment` and `rewrite_doc_comment` call `identify_comment`, which detects the first contiguous group of same-style comments or a complete block comment. If comments can be handled without full normalization or wrapping, `light_rewrite_comment` only trims/alines indentation. Otherwise `rewrite_comment_inner` builds a `CommentRewrite`, strips existing delimiters line by line, and delegates each line to `handle_line`.

`handle_line` first flushes pending itemized blocks or fenced code blocks, then detects new code fences and markdown item blocks. It decides whether to start a new comment line, whether to wrap with `rewrite_string`, and when to preserve URLs, markdown headings, table-like rows, and doc-comment double-space line breaks. `finish` flushes unterminated code blocks and final itemized blocks, appends the closer, and removes accidental trailing opener space.

Recovery helpers obtain snippets from `RewriteContext`, rewrite any comment-only span, and choose a space or newline separator based on original layout and width. Lost-comment detection compares reduced comment payloads rather than raw formatting.

## Dependencies
The file depends on `Config`, `RewriteContext`, `Shape`, `Indent`, `StringFormat`, `rewrite_string`, rustc `Span`, tracing, itertools `MultiPeek`, and crate utilities for widths, newline counts, and indentation trimming. It also calls `crate::format_code_block` for Rust code blocks inside doc comments.

## Integration points
Formatting modules call these APIs when combining rewritten fragments with comments that appeared in skipped spans. String and doc-comment formatting integrate through `rewrite_string` and `format_code_block`. Error reporting integrates through `recover_comment_removed`, which records `ErrorKind::LostComment` when `error_on_unformatted` is enabled.

## Risks
The character classifier is a hand-written lexer with subtle raw-string, nested-block-comment, and char-literal transitions; regressions can hide or invent comment boundaries. Comment wrapping deliberately avoids URLs, reference links, markdown tables, and headers, so false positives or false negatives affect formatting stability. Markdown list recognition is intentionally incomplete and could misformat uncommon valid CommonMark or reject useful cases. `recover_comment_removed` compares reduced payloads, so delimiter-only or whitespace-only changes are ignored by design.

## Test/build signals
Inline tests cover `CharClasses`, `CommentCodeSlices`, doc-comment rewriting, uncommented searches, comment detection, normal-code filtering, and itemized-block recognition/rejection. Meaningful validation should also run rustfmt's broader formatting suite because many call sites exercise span recovery and doc comment formatting indirectly.
