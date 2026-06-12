# Research: sources/rust/tests/ui/did_you_mean/bad-assoc-pat.rs

## Purpose
Exercises a focused parser, resolver, or type-checker did-you-mean diagnostic and its suggestions.

## Important APIs/Data Structures
Primary Rust items: `fn main`, `macro_rules! pat`, `macro_rules! ty`, `fn check_macros`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; `match` arms drive pattern or type-checking coverage; macros or procedural macros are part of the diagnostic surface.

## Dependencies
The file integrates directly with the UI test harness through its path, source annotations, and matching expected-output files.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Suggestion ranking can change when name resolution, type inference, or import visibility rules are adjusted.

## Test/Build Signals
Expected diagnostic annotations: ERROR=12. Representative annotations: ERROR: missing angle brackets in associated item path; ERROR: no associated function or constant named `AssocItem` found; ERROR: missing angle brackets in associated item path; ERROR: no associated function or constant named `AssocItem` found.
