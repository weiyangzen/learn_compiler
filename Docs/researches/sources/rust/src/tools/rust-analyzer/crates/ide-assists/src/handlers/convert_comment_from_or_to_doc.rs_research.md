# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/convert_comment_from_or_to_doc.rs

## Purpose
This handler converts ordinary comments to doc comments and doc comments back to ordinary comments, supporting line and block comment shapes and choosing inner or outer doc placement where syntactically appropriate.

## Important APIs/Data Structures
- `convert_comment_from_or_to_doc(acc, ctx)` dispatches based on `comment.kind().doc`.
- `doc_to_comment` removes doc-comment markers from line or block comments.
- `comment_to_doc` applies `//!`/`///` or `/*!`/`/**` based on `CommentPlacement`.
- `can_be_doc_comment` decides whether a normal comment can become inner or outer documentation.
- `relevant_line_comments` and `line_comments_text_range` group adjacent line comments and include indentation in the replacement range.

## Control Flow
The handler finds the comment token at the cursor. If the comment is already a doc comment, it computes the grouped line-comment range or block range and replaces doc prefixes with ordinary comment prefixes, adjusting block alignment. If it is ordinary, `can_be_doc_comment` first requires the comment to be at file start or preceded by newline; file-start comments become inner docs, and comments whose parent syntax kind is a documentable item become outer docs. The edit then rewrites prefixes across the relevant comment group or block text.

## Dependencies
The file uses syntax comment metadata, whitespace and sibling traversal, indentation helpers, `TextRange`, and `itertools::join`. It has no HIR dependency.

## Integration Points
The assist registers `doc_to_comment` and `comment_to_doc` refactor rewrites. It overlaps conceptually with comment block conversion but maintains its own relevant-line-comment helper for doc conversion ranges and indentation handling.

## Risks
The eligibility logic is syntactic and conservative; it may allow uncommon inner docs in some contexts and reject comments that humans might reasonably want converted. Block comment conversion adjusts spacing after leading `*`, which can disturb carefully aligned block comments. The line range computation subtracts indentation width and assumes four-space indent levels.

## Test/Build Signals
Tests cover ordinary-to-doc and doc-to-ordinary conversions for line and block comments, inner vs outer placement, grouped line comments, indentation, and invalid inline/interior comment cases.
