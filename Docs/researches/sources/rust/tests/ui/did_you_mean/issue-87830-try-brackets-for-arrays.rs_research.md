# Research: sources/rust/tests/ui/did_you_mean/issue-87830-try-brackets-for-arrays.rs

## Purpose
Exercises a focused parser, resolver, or type-checker did-you-mean diagnostic and its suggestions.

## Important APIs/Data Structures
Primary Rust items: `fn main`, `const FOO`, `const BAR`, `fn foo`, `fn bar`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics.

## Dependencies
The file integrates directly with the UI test harness through its path, source annotations, and matching expected-output files.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Suggestion ranking can change when name resolution, type inference, or import visibility rules are adjusted.

## Test/Build Signals
Expected diagnostic annotations: ERROR=4. Representative annotations: ERROR: this is a block expression, not an array; ERROR: this is a block expression, not an array; ERROR: this is a block expression, not an array; ERROR: expected one of.
