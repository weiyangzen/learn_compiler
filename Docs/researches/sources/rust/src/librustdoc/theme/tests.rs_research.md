# Research: sources/rust/src/librustdoc/theme/tests.rs

## Purpose
This file unit-tests the CSS parser and theme comparison logic in `theme.rs`.

## Important APIs/Data Structures
The tests use `load_css_paths` to parse CSS snippets and `get_differences` to compare parsed selector maps. They inspect `CssPath` entries for selectors, children, and property values.

## Control Flow
The tests feed small CSS strings into the parser and assert either that no differences are reported or that the expected missing selector/variable message appears. Cases cover block comments, line comments, selector concatenation, nested at-rules, minified CSS, `:root` variable handling, empty input, invalid selector-only input, and values containing braces or semicolons inside `url(...)`.

## Dependencies
The file depends directly on `theme.rs` internals via `use super::*`. One test includes `../html/static/css/noscript.css` and compares it with its minified form.

## Integration Points
It is compiled through `#[cfg(test)] mod tests;` in `theme.rs` and validates rustdoc's theme validation parser.

## Risks
Tests are intentionally parser-focused and do not prove browser-level CSS correctness. The included static CSS path couples the test to rustdoc's source tree layout.

## Test/Build Signals
The file defines eight `#[test]` functions and is the primary local test signal for `theme.rs`.
