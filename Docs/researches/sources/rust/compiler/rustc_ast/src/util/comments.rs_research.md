# Research: sources/rust/compiler/rustc_ast/src/util/comments.rs

## Purpose
This file provides comment metadata plus helpers for detecting documentation links and beautifying doc comment text for user-facing tools. It is used by rustdoc-style consumers rather than rustc's core semantic compilation path.

## Important APIs/Data Structures
- `CommentStyle` classifies comments as isolated, trailing, mixed, or blank-line layout markers.
- `Comment` stores style, normalized lines, and byte position.
- `may_have_doc_links` is a fast conservative check that looks for `[` before running more expensive doc-link logic.
- `beautify_doc_string` trims common block-comment decoration, leading star columns, and all-star first/last lines while preserving meaningful text.

## Control Flow
`beautify_doc_string` first splits multiline text. `get_vertical_trim` removes all-star boundary lines. `get_horizontal_trim` computes a shared prefix containing whitespace and a star column, with special handling for block comments and empty edge lines. If either trimming step changes the input, the function joins the adjusted lines and interns a new `Symbol`; otherwise it returns the original symbol.

## Dependencies
The module depends on `rustc_span::{BytePos, Symbol}` and `crate::token::CommentKind`. The test module is compiled under `cfg(test)`.

## Integration Points
Rustdoc and other user-facing doc consumers can call `beautify_doc_string` to display block comments without visual `*` scaffolding. Lexer/parser comment collection can populate `Comment` values and use `CommentStyle` to preserve layout decisions.

## Risks
The trimming logic intentionally uses heuristics. Over-trimming can remove meaningful leading `*` characters, while under-trimming produces noisy docs. Symbol interning is avoided when possible, so changes should preserve the no-change fast path.

## Test/Build Signals
`util/comments/tests.rs` directly tests block-doc trimming, line-doc preservation, and empty/starred block behavior. Broader rustdoc output tests should catch display regressions.
