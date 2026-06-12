# Research: sources/rust/src/tools/clippy/clippy_lints/src/functions/too_many_lines.rs

## Purpose
This file implements `TOO_MANY_LINES`, counting code-bearing source lines in function bodies and warning when the configured threshold is exceeded.

## Important APIs/Data Structures
The entry point is `check_fn`. The line counter uses `SpanRangeExt::check_source_text` on `body.value.span`, strips surrounding block braces when present, trims blank edges, and tracks block comments to count only lines containing code.

## Control Flow
The checker skips closures to avoid duplicate reports inside parent bodies and skips external macro spans. It scans each source line, ignoring empty lines, single-line comments, and block-comment-only segments. If the computed count exceeds `too_many_lines_threshold`, it emits the lint at the definition span.

## Dependencies
This module depends on rustc HIR body spans, source map text extraction, `LintContext`, and Clippy diagnostics/source utilities.

## Integration Points
`functions/mod.rs` calls `check_fn` for every checked function, passing the configured line threshold.

## Risks
The count is source-text based, so macro expansion, unusual formatting, strings containing comment markers, and source map availability can affect behavior. It intentionally does not inspect closures independently.

## Test/Build Signals
Tests should include comments, block comments spanning lines, blank lines, expression-bodied functions, block-bodied functions, closures, macro-generated functions, and threshold edge cases.
