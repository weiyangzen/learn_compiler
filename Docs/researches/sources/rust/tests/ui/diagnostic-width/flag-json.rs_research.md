# Research: sources/rust/tests/ui/diagnostic-width/flag-json.rs

## Purpose
Exercises diagnostic rendering at constrained widths, including wrapping, trimming, labels, tabs, and JSON or human output modes. In-file comments add: This test checks that `-Z output-width` effects the JSON error output by restricting it to an arbitrarily low value so that the effect is visible.

## Important APIs/Data Structures
Primary Rust items: `fn main`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics.

## Dependencies
Compiletest directives: compile-flags: --diagnostic-width=20 --error-format=json.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Output can regress through changes in Unicode width accounting, tab expansion, trimming, or wrapping heuristics.

## Test/Build Signals
Expected diagnostic annotations: ERROR=1, NOTE=2. Representative annotations: ERROR: mismatched types; NOTE: expected `()`, found integer; NOTE: expected due to this. Build/test controls: compile-flags: --diagnostic-width=20 --error-format=json.
