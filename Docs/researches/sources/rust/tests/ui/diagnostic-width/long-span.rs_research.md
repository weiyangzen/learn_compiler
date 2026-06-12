# Research: sources/rust/tests/ui/diagnostic-width/long-span.rs

## Purpose
Exercises diagnostic rendering at constrained widths, including wrapping, trimming, labels, tabs, and JSON or human output modes.

## Important APIs/Data Structures
Primary Rust items: `const C`, `const D`, `fn main`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics.

## Dependencies
Compiletest directives: revisions: shortest short long longest; [shortest] compile-flags: --diagnostic-width=4; [short] compile-flags: --diagnostic-width=12 -Zunstable-options --json=diagnostic-unicode; [long] compile-flags: --diagnostic-width=80 -Zunstable-options --json=diagnostic-unicode; [longest] compile-flags: --diagnostic-width=120.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Output can regress through changes in Unicode width accounting, tab expansion, trimming, or wrapping heuristics.

## Test/Build Signals
Expected diagnostic annotations: ERROR=2. Representative annotations: ERROR: E0369; ERROR: E0308. Build/test controls: revisions: shortest short long longest; [shortest] compile-flags: --diagnostic-width=4; [short] compile-flags: --diagnostic-width=12 -Zunstable-options --json=diagnostic-unicode; [long] compile-flags: --diagnostic-width=80 -Zunstable-options --json=diagnostic-unicode; [longest] compile-flags: --diagnostic-width=120.
