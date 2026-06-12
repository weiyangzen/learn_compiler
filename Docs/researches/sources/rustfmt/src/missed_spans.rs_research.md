# Research: sources/rustfmt/src/missed_spans.rs

## Purpose
This file implements `FmtVisitor` handling for spans between already-formatted AST nodes. Its job is to preserve or normalize "missed" source text: comments, whitespace, blank lines, semicolons, and unformatted code fragments that occur between visitor positions.

## Important APIs/Data Structures
`SnippetStatus` tracks the current slice offset, trailing whitespace start, and current source line. Public visitor methods are `format_missing`, `format_missing_with_indent`, and `format_missing_no_indent`. Internal helpers include `format_missing_inner`, `push_vertical_spaces`, `write_snippet`, `process_comment`, and `process_missing_code`.

## Control Flow
Formatting starts from `self.last_pos` and an `end` byte position. Empty or whitespace-only ranges are handled cheaply, while substantive ranges go through `write_snippet_inner`. That function splits transformed source into `CommentCodeSlices`, routes comments through `rewrite_comment`, preserves configurable blank-line counts, and copies unformatted code while trimming trailing whitespace on in-range lines.

## Dependencies
It depends on comment classification/rewriting, file-line filtering, coverage transformation, span utilities, newline counters, indentation/shape primitives, and `FmtVisitor` buffer state.

## Integration Points
This module is an extension impl on `FmtVisitor`, so it is used by the main formatting visitor whenever traversal needs to bridge source gaps. It also honors `out_of_file_lines_range!`, making it part of partial-formatting behavior.

## Risks
The code is byte-offset sensitive and assumes snippets, line counts, CRLF counts, and transformed snippets remain aligned enough for slicing. Inline comment handling differs by style edition, so edition changes can alter spacing. The initial semicolon fast path is explicitly a hack for macro/trailing-semicolon cases.

## Test/Build Signals
No local unit tests appear in this file. Coverage is likely through rustfmt formatting fixtures that exercise comments, blank lines, macros with semicolons, CRLF text, and file-line ranges.
