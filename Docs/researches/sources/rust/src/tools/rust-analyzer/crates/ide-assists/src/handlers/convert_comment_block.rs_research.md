# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/convert_comment_block.rs

## Purpose
This handler converts ordinary comments between consecutive line-comment form and block-comment form while preserving indentation and comment kind.

## Important APIs/Data Structures
- `convert_comment_block(acc, ctx)` dispatches between `block_to_line` and `line_to_block`.
- `relevant_line_comments(comment)` collects adjacent line comments with the same prefix across single-line whitespace.
- `line_comment_text(indentation, comm)` strips the line prefix and at most one leading space before building a block body.
- `CommentKind`, `CommentShape`, `IndentLevel`, `Whitespace`, `Direction`, and `TextRange` drive token-level comment handling.

## Control Flow
The handler finds a comment token and requires it to be alone on its line by checking previous whitespace for a newline. For block comments, it strips the block delimiters, trims the body, maps each line to a line comment with the same doc-ness/kind but line shape, and preserves indentation between lines. For line comments, it collects the full adjacent sequence, computes a replacement range from the first through last comment, converts each line to block body text using the invocation indentation, and wraps the result with a block prefix and closing `*/`.

## Dependencies
The file depends on `syntax` token APIs, comment classification, whitespace traversal, and `itertools::Itertools::join`. It uses only the local assist registry and no semantic analysis.

## Integration Points
The assist registers either `block_to_line` or `line_to_block` as a refactor rewrite. The helper functions are `pub(crate)` where useful for tests or nearby comment assists.

## Risks
Comment formatting is text-sensitive. The line-to-block path intentionally strips at most one leading space, which may affect aligned ASCII art or intentionally spaced comments. The block-to-line path trims the full block body, which can remove leading/trailing blank padding. Applicability requires the comment to be alone on its line, avoiding inline-comment rewrites.

## Test/Build Signals
Tests cover line-to-block and block-to-line conversions, adjacent comment grouping, indentation behavior, blank lines, and non-applicability for inline comments. The implementation is syntactic, so unit assist snapshots are the primary signal.
