# Research: sources/rust/src/librustdoc/passes/lint/html_tags/tests.rs

## Purpose
This file provides focused unit tests for the private `TagParser` in `html_tags.rs`, especially around malformed nesting and tag-like text inside quoted attributes.

## Important APIs/Data Structures
The tests import `super::*`, instantiate `TagParser::new()`, and collect diagnostics through a closure passed to `extract_tags`. `RefCell<Vec<_>>` is used so the callback can mutate the diagnostic list while matching the parser callback signature.

## Control Flow
Each test creates a markdown/HTML fragment, calls `extract_tags` over one or more ranges, and asserts the number of emitted diagnostics or parser stack state. The multi-event tests split the input manually, including line-by-line splitting, to verify that parser state for quotes and attributes survives across separate calls.

## Dependencies
The tests depend directly on private implementation details from `html_tags.rs`: `TagParser`, `extract_tags`, its diagnostic tuple shape, and range offsets.

## Integration Points
These tests are compiled through the `#[cfg(test)] mod tests;` declaration in `html_tags.rs`. They validate a low-level parser used by the rustdoc `INVALID_HTML_TAGS` lint.

## Risks
Because they test private internals, changes to callback shape or parser state can require test updates even if public lint behavior remains unchanged. The cases are intentionally narrow and do not replace end-to-end rustdoc diagnostics.

## Test/Build Signals
The file defines five `#[test]` functions covering nested unclosed tags, tag-like strings in single-line attributes, multiline attributes, split events, and multiline split events.
