# Research: sources/rust/tests/ui/did_you_mean/issue-38054-do-not-show-unresolved-names.rs

## Purpose
Exercises a focused parser, resolver, or type-checker did-you-mean diagnostic and its suggestions.

## Important APIs/Data Structures
Primary Rust items: `fn main`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics.

## Dependencies
Compiletest directives: edition:2015. Source-level dependencies: use Foo; //~ ERROR unresolved; use Foo1; //~ ERROR unresolved.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Suggestion ranking can change when name resolution, type inference, or import visibility rules are adjusted.

## Test/Build Signals
Expected diagnostic annotations: ERROR=2. Representative annotations: ERROR: unresolved; ERROR: unresolved. Build/test controls: edition:2015.
