# Research: sources/rust/src/librustdoc/theme.rs

## Purpose
This module parses CSS into a selector tree and compares custom themes against rustdoc's baseline CSS to report missing selectors and required variables.

## Important APIs/Data Structures
`CssPath` stores CSS properties in `rules` and nested selectors in `children`. Public functions are `parse_selectors`, `load_css_paths`, `get_differences`, and `test_theme_against`.

## Control Flow
Low-level helpers parse strings, parenthesized sections, block comments, line comments, property names, and property values while preserving syntactically meaningful content. `parse_selectors` collects selector text until `{`, normalizes `:root[data-theme...]` to `:root`, minifies selector syntax, and delegates to `parse_rules`. `parse_rules` reads properties for normal selectors and nested selector blocks for at-rules, merging duplicate selector entries. `get_differences` recursively checks baseline selectors and ensures `:root` variables are present in the compared theme.

## Dependencies
The parser uses `FxIndexMap` to preserve rule ordering, `minifier::css` for selector normalization, filesystem reads for theme files, and rustc diagnostics for parse/load errors.

## Integration Points
`test_theme_against` is called by rustdoc theme validation code to compare a user-supplied CSS file against an origin map.

## Risks
This is a lightweight parser, not a full CSS implementation. Complex CSS constructs can be skipped or normalized unexpectedly. At-rules intentionally expect child selectors rather than direct properties.

## Test/Build Signals
The sibling `theme/tests.rs` file covers comments, text parsing, comparison, empty/invalid CSS, minification, media queries, CSS variables, and unusual property values.
