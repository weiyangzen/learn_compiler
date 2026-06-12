# Research: sources/rust/tests/ui/did_you_mean/compatible-variants.rs

## Purpose
Exercises a focused parser, resolver, or type-checker did-you-mean diagnostic and its suggestions.

## Important APIs/Data Structures
Primary Rust items: `enum Hey`, `struct Foo`, `fn f`, `fn a`, `fn b`, `fn c`, `fn d`, `fn main`, `enum A`, `struct A2`, `enum B`, `fn foo`, ... .

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; looping constructs exercise parser or control-flow diagnostics; `for` loops participate in pattern, iterator, or drop-scope checks.

## Dependencies
The file integrates directly with the UI test harness through its path, source annotations, and matching expected-output files.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Suggestion ranking can change when name resolution, type inference, or import visibility rules are adjusted.

## Test/Build Signals
Expected diagnostic annotations: ERROR=13, HELP=14. Representative annotations: ERROR: mismatched types; HELP: try adding an expression; ERROR: mismatched types; HELP: try adding an expression.
