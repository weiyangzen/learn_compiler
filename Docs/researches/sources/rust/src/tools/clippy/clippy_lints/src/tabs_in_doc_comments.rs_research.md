# Research: sources/rust/src/tools/clippy/clippy_lints/src/tabs_in_doc_comments.rs

## Purpose

Implements the style `TABS_IN_DOC_COMMENTS` lint, warning on tab characters inside doc comments and suggesting spaces.

## Important APIs/Data Structures

`warn_if_tabs_in_doc` processes `ast::Attribute` doc comments. `get_chunks_of_tabs` returns byte ranges for contiguous tab groups using `char_indices`, so Unicode before tabs is handled correctly. The file also includes unit tests for the helper.

## Control Flow

`check_attribute` calls `warn_if_tabs_in_doc` for every attribute. For each tab group, the code constructs a span offset past the three-character doc-comment delimiter and suggests four spaces per tab.

## Dependencies

Depends on rustc AST attributes and doc-comment representation, byte-position span arithmetic, early lint diagnostics, and applicability.

## Integration Points

Runs as an `EarlyLintPass` because doc comments are still visible as AST attributes. The helper unit tests are local to the lint module and exercise pure string scanning independent of Clippy UI tests.

## Risks

The replacement policy always uses four spaces per tab and is maybe incorrect because display width can depend on context. Span math assumes the doc-comment delimiter size accounted for by `+3`.

## Test/Build Signals

Signals include the built-in unit tests for `get_chunks_of_tabs` with empty strings, single/double tabs, start/end positions, and Unicode. UI tests should verify outer/inner doc comments and rustfix spans.
