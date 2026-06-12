# Research: sources/rust-clippy/clippy_lints/src/methods/read_line_without_trim.rs

## Purpose
Detects uses of a `String` filled by `Stdin::read_line` where the first later use will predictably fail because the buffer still contains a trailing newline.

## Important APIs/Data Structures
The public entry point is `pub fn check`. Helpers `expr_is_string_literal_without_trailing_newline` and `parse_fails_on_trailing_newline` restrict the lint to known-failing parse/comparison cases.

## Control Flow
The function verifies the receiver is `Stdin` and the argument is a local string binding. It then scans the first use after the `read_line` call. It lints numeric/bool/float `parse`, `ends_with` checks against string literals without newlines, and equality comparisons with such literals, suggesting `trim_end()` at the use site.

## Dependencies
Uses local-use visitors, parent-expression lookup, HIR method and binary expressions, type inspection for `Result` and parse output types, and diagnostics with notes.

## Integration Points
Emits `READ_LINE_WITHOUT_TRIM`. It is called from method analysis after recognizing `read_line`.

## Risks
Only the first use is considered to avoid false positives after mutation. The intentionally narrow parse type list reduces coverage but keeps certainty high.

## Test/Build Signals
Tests should include failing parses, string comparisons, `ends_with`, a mutation before parse, non-stdin `read_line`, and literals that already include newlines.
