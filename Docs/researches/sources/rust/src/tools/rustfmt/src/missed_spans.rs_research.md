# Research: sources/rust/src/tools/rustfmt/src/missed_spans.rs

## Purpose
This file implements recovery formatting for source spans that the main AST visitor did not rewrite directly. It preserves or normalizes comments, blank lines, whitespace, and skipped code between `FmtVisitor::last_pos` and a target `BytePos`.

## Important APIs/data structures
`SnippetStatus` tracks the current line, current line start offset, and pending trailing whitespace. `FmtVisitor::format_missing`, `format_missing_with_indent`, and `format_missing_no_indent` are the public entry points. `write_snippet_inner`, `process_comment`, and `process_missing_code` are the core helpers.

## Control flow
The entry methods compute a missing span from `last_pos` to `end`, update `last_pos`, and either emit vertical whitespace or split the snippet with `CommentCodeSlices`. Comment slices are rewritten through `rewrite_comment`; blank-line slices are bounded by configured blank line limits; remaining code is copied with trailing whitespace trimming.

## Dependencies
The implementation depends on `CommentCodeSlices`, `rewrite_comment`, `transform_missing_snippet`, `Shape`, `Indent`, file-line filtering, and snippet utilities such as `count_newlines`, `count_lf_crlf`, and `last_line_width`.

## Integration points
This is part of `FmtVisitor` and is called whenever the visitor advances past unformatted trivia or skipped source. It cooperates with `file_lines` range selection and with style edition behavior for same-line comments.

## Risks
The code uses byte offsets into transformed snippets and original snippets, so off-by-one errors can corrupt output. Same-line comments, CRLF accounting, skipped file-line ranges, and comments after macros are especially sensitive.

## Test/build signals
Useful signals are rustfmt formatting tests involving comments, partial formatting through `file_lines`, macro trailing semicolons, blank-line lower and upper bounds, and CRLF files.
