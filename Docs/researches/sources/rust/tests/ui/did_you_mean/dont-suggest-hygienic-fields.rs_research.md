# Research: sources/rust/tests/ui/did_you_mean/dont-suggest-hygienic-fields.rs

## Purpose
Exercises a focused parser, resolver, or type-checker did-you-mean diagnostic and its suggestions. In-file comments add: Regression test for issue #116334. Don't include hygienic fields from different syntax contexts in

## Important APIs/Data Structures
Primary Rust items: `fn main`. Important attributes: `#[derive(Default)]`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; `for` loops participate in pattern, iterator, or drop-scope checks.

## Dependencies
The file integrates directly with the UI test harness through its path, source annotations, and matching expected-output files.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Suggestion ranking can change when name resolution, type inference, or import visibility rules are adjusted.

## Test/Build Signals
Expected diagnostic annotations: ERROR=6, HELP=2. Representative annotations: ERROR: no field `field` on type `Compound`; ERROR: no field `fieeld` on type `Compound`; ERROR: struct `Compound` does not have a field named `field`; ERROR: pattern requires `..` due to inaccessible fields.
