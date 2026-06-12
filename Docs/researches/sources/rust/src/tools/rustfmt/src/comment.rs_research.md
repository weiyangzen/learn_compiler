# Research: sources/rust/src/tools/rustfmt/src/comment.rs

## Purpose

`comment.rs` is rustfmt's comment detection, preservation, and rewriting module. It classifies Rust line/block/doc/custom comments, rewrites comment bodies under width and normalization settings, recovers comments from source spans that the AST rewrite path skipped, and provides low-level scanners that distinguish code, strings, and comments.

## Important APIs and Data Structures

- `CommentStyle` models `//`, `///`, `//!`, `/* */`, `/** */`, `/*! */`, and custom line-comment openers.
- `comment_style`, `rewrite_comment`, `rewrite_doc_comment`, `rewrite_missing_comment`, `recover_missing_comment_in_span`, and `recover_comment_removed` are the main formatting and recovery entry points.
- `FindUncommented`, `find_comment_end`, `contains_comment`, `filter_normal_code`, and `CommentCodeSlices` expose comment-aware scanning utilities.
- `CharClasses`, `LineClasses`, `CodeCharKind`, and `FullCodeCharKind` form the lexer-like state machine used to classify characters and lines.
- `CommentRewrite`, `CodeBlockAttribute`, and `ItemizedBlock` are internal helpers for wrapped comments, doc-comment code fences, and Markdown list/block-quote formatting.

## Control Flow

The rewrite path starts by identifying the first contiguous group of comments with a compatible style. If full rewriting is disabled, `light_rewrite_comment` only trims and aligns; otherwise `rewrite_comment_inner` builds a `CommentRewrite` state machine. Each line is stripped of delimiters, classified for code fences or itemized Markdown, optionally wrapped with `rewrite_string`, then reassembled with the appropriate opener, line prefix, and closer.

Doc code fences are buffered until their closing backticks. If the fence attributes describe Rust and `format_code_in_doc_comments` is enabled, the buffer is sent through `format_code_block` with a narrowed max width. Missing-comment recovery rewrites comments from raw `Span` snippets and chooses inline versus newline insertion based on original layout and width.

The scanning path is independent: `CharClasses` walks characters while tracking normal code, quoted strings, raw strings, char literals, nested block comments, line comments, and strings inside block comments. Higher-level iterators group these classifications into lines or alternating code/comment slices.

## Dependencies

This file depends on rustfmt `Config`, `RewriteContext`, `Shape`, `Indent`, `rewrite_string`, formatting errors, source snippets, and utility width/newline helpers. It uses `rustc_span::Span`, `itertools::MultiPeek`, and `tracing` for detailed state-machine logging. Doc-comment code formatting integrates with `crate::format_code_block`.

## Integration Points

Expression, item, list, pattern, and module rewriters call this module when AST formatting leaves comments between spans or when comments are embedded in rewritten text. `recover_comment_removed` feeds lost-comment diagnostics into the formatting report when configured. The `FindUncommented` and slicing APIs are shared infrastructure for code paths that need to find syntax without matching inside comments.

## Risks

The scanner is deliberately lexical rather than a full Rust parser, so raw strings, nested comments, CRLF handling, and char-literal ambiguity are high-risk edge cases. Comment rewriting can accidentally alter Markdown semantics, especially URLs, reference links, tables, double-space doc-comment line breaks, and list markers. Lost-comment detection compares reduced comment payloads; delimiter or whitespace changes are tolerated, but payload changes must not be missed. Formatting code inside doc comments can also change examples in ways users may not expect.

## Test/Build Signals

Local unit tests cover character classification, code/comment slicing, uncommented search, comment containment, normal-code filtering, doc-comment formatting, and itemized-block detection/rejection. Broader build signals include rustfmt UI tests for comment preservation, `wrap_comments`, `normalize_comments`, doc-comment code blocks, and `error_on_unformatted` lost-comment reporting.
