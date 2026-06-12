# Research: sources/rust-clippy/clippy_lints/src/tabs_in_doc_comments.rs

## Purpose
Implements the `TABS_IN_DOC_COMMENTS` style lint. It warns on tab characters inside doc comments and suggests replacing each contiguous tab group with four spaces per tab.

## Important APIs/Data Structures
`TabsInDocComments` is an `EarlyLintPass`. `warn_if_tabs_in_doc` handles AST doc-comment attributes, and `get_chunks_of_tabs` returns byte-offset ranges for contiguous tab groups.

## Control Flow
`check_attribute` delegates every attribute to `warn_if_tabs_in_doc`. For doc comments, the string is scanned for tab chunks, then each chunk is converted into a source span by offsetting from the attribute span past the opening delimiter. Each chunk gets a `MaybeIncorrect` suggestion with repeated spaces.

## Dependencies
The lint depends on AST attributes, `AttrKind::DocComment`, byte-position span construction, and Clippy diagnostic suggestions. The scanner uses `char_indices` to keep byte offsets correct for Unicode text.

## Integration Points
It runs early because doc comments are available as AST attributes. The local unit tests exercise the tab scanner independently of the lint framework.

## Risks
Suggestions are only `MaybeIncorrect` because tab width can be context-dependent, especially in diagrams. Manual span math assumes the doc comment opening delimiter is three bytes.

## Test/Build Signals
This file contains inline unit tests for `get_chunks_of_tabs`, including Unicode, empty strings, single/multiple tab groups, and start/end positions. UI tests should still cover actual doc-comment diagnostics and span placement.
