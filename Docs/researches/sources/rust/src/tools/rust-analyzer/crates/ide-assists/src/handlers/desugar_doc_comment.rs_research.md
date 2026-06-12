# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/desugar_doc_comment.rs

## Purpose
Implements `desugar_doc_comment`, converting Rust doc comments into equivalent `#[doc = r"..."]` or `#![doc = r"..."]` attributes.

## Important APIs/Data Structures
The handler works on `ast::Comment` tokens and uses `CommentPlacement` to distinguish inner and outer docs. For line comments, it gathers adjacent relevant comments through `relevant_line_comments`; for block comments, it trims the block delimiters directly. It uses `required_hashes` to choose a raw string delimiter that can contain the documentation text safely.

## Control Flow
The assist first finds a comment token and rejects non-doc comments. It requires the comment to be alone on its line by checking preceding whitespace for a newline. For block comments, the edit target is the single comment range. For line comments, the target spans the contiguous relevant comment group. It extracts normalized documentation text, removes indentation for block comments, joins line-comment text with newlines, chooses `#` versus `#!` from placement, and replaces the target with a raw-string doc attribute.

## Dependencies
Dependencies include `either::Either`, `itertools::Itertools`, syntax token APIs, `IndentLevel`, `TextRange`, comment helpers from `handlers::convert_comment_block`, and `utils::required_hashes`.

## Integration Points
The assist is registered as `AssistId::refactor_rewrite("desugar_doc_comment")`. It is purely local and token-based, with no HIR or usage-search integration.

## Risks
Comment grouping must avoid crossing unrelated chunks or mixing different comment kinds. Raw-string hash calculation must account for embedded quotes and hashes in doc text. Block-comment indentation trimming can alter intended leading spaces if indentation detection is wrong. End-of-line doc comments are deliberately rejected.

## Test/Build Signals
Tests cover outer and inner line docs, indentation, multiline line-doc groups, end-of-line rejection, different prefixes, separate chunks, block docs, inner block docs, block indentation, and raw string delimiter needs.
