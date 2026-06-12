# Research: sources/rust/tests/ui/diagnostic-width/tab-column-numbers.rs

## Purpose
Exercises diagnostic rendering at constrained widths, including wrapping, trimming, labels, tabs, and JSON or human output modes. In-file comments add: Test for #109537: ensure that column numbers are correctly generated when using hard tabs.

## Important APIs/Data Structures
Primary Rust items: `fn main`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; `for` loops participate in pattern, iterator, or drop-scope checks.

## Dependencies
Compiletest directives: aux-build:tab_column_numbers.rs. Source-level dependencies: compiletest: aux-build:tab_column_numbers.rs; extern crate tab_column_numbers.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Output can regress through changes in Unicode width accounting, tab expansion, trimming, or wrapping heuristics. The test depends on auxiliary crate build order and metadata being visible to the downstream test.

## Test/Build Signals
Expected diagnostic annotations: ERROR=1. Representative annotations: ERROR: method `method` is private. Build/test controls: aux-build:tab_column_numbers.rs.
