# Research: sources/rust/compiler/rustc_ast/src/util/comments/tests.rs

## Purpose
This file contains unit tests for `beautify_doc_string`, validating how doc comment text is normalized before display.

## Important APIs/Data Structures
- Each test runs inside `create_default_session_globals_then` so symbol interning and session-global state are initialized.
- Tests call `beautify_doc_string(Symbol::intern(...), CommentKind::{Block, Line})`.
- Expected values assert exact normalized strings.

## Control Flow
The block-comment tests feed multiline strings with leading stars, multiple star columns, code-like `*` usage, and blank lines. The line-comment test verifies that line docs are returned unchanged for leading spaces, bang prefixes, and plain text. `test_doc_blocks` checks block-specific trimming around markdown headings and empty starred lines.

## Dependencies
The tests depend on `rustc_span::create_default_session_globals_then`, `Symbol`, the parent module's `beautify_doc_string`, and `crate::token::CommentKind`.

## Integration Points
These tests are the local safety net for `comments.rs`. They make the expected behavior concrete for rustdoc-facing output without needing to run full rustdoc integration tests.

## Risks
The cases are focused and do not cover every possible indentation shape, Unicode whitespace, or malformed block decoration. Because assertions are exact strings, legitimate formatting policy changes require coordinated updates here.

## Test/Build Signals
Running the `rustc_ast` crate tests should execute these unit tests under `cfg(test)`. Failures point directly to doc-comment beautification behavior.
