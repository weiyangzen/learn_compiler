# Research: sources/rust-clippy/clippy_lints/src/four_forward_slashes.rs

## Purpose

`four_forward_slashes.rs` catches outer comments starting with `////` immediately before an item, which likely meant to be doc comments written as `///`.

## Important APIs/Data Structures

The pass is `FourForwardSlashes`. The helper `contains_bare_cr` prevents machine-applicable doc-comment fixes when source text contains bare carriage returns. The lint uses item spans, existing doc-comment attributes, and source file line access.

## Control Flow

`check_item` skips macro expansions, builds a span from preceding doc attributes to the item start, then walks source lines upward until it reaches non-comment/non-attribute text. Lines beginning with exactly four slashes, excluding more slashes or inner-doc `//!` style, are collected and converted into multipart suggestions that remove one slash.

## Dependencies

Dependencies include `LateContext`, `LintContext`, source-map line APIs, `SpanRangeExt`, `itertools::tuple_windows`, and rustc HIR item traversal.

## Integration Points

This is an item-level lint that uses source text rather than HIR attributes because `////` is not a doc attribute. It integrates with Clippy diagnostics as a suspicious comment typo check.

## Risks

Risk lies in source-span reconstruction and preserving line endings. The lint intentionally stops at the previous item, avoids expansions, and downgrades to help when bare CR characters would make generated doc comments invalid.

## Test/Build Signals

Tests should include one and multiple `////` lines, `/////` non-matches, `////!` non-matches, surrounding attributes, blank lines, CR-only text, macro expansions, and machine-applicable suggestions.
