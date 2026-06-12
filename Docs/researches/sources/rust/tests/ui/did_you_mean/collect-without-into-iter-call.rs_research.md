# Research: sources/rust/tests/ui/did_you_mean/collect-without-into-iter-call.rs

## Purpose
Exercises a focused parser, resolver, or type-checker did-you-mean diagnostic and its suggestions. In-file comments add: Tests that the compiler suggests an iterator method when an `Iterator` method is called on something that implements `IntoIterator`.

## Important APIs/Data Structures
Primary Rust items: `fn main`, `fn items`, `fn process`, `struct Demo`, `fn count_odds_param`, `fn count_odds_explicit_deref`, `impl Demo`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; `for` loops participate in pattern, iterator, or drop-scope checks.

## Dependencies
The file integrates directly with the UI test harness through its path, source annotations, and matching expected-output files.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Suggestion ranking can change when name resolution, type inference, or import visibility rules are adjusted.

## Test/Build Signals
Expected diagnostic annotations: ERROR=7, HELP=7. Representative annotations: ERROR: no method named `map` found for opaque type `impl IntoIterator<Item = i32>` in the current scope; HELP: : call `.into_iter()` first; ERROR: no method named `collect` found for opaque type `impl IntoIterator<Item = i32>` in the current scope; HELP: : call `.into_iter()` first.
