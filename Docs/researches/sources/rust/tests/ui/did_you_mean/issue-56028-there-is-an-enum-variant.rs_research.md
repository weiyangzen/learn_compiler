# Research: sources/rust/tests/ui/did_you_mean/issue-56028-there-is-an-enum-variant.rs

## Purpose
Exercises a focused parser, resolver, or type-checker did-you-mean diagnostic and its suggestions.

## Important APIs/Data Structures
Primary Rust items: `enum PutDown`, `enum AffixHeart`, `enum CauseToBe`, `enum Determine`, `enum TableDishesAction`, `enum Solidify`, `enum UnorderedCollection`, `fn setup`, `fn main`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics.

## Dependencies
Compiletest directives: edition:2015.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Suggestion ranking can change when name resolution, type inference, or import visibility rules are adjusted.

## Test/Build Signals
Expected diagnostic annotations: ERROR=2. Representative annotations: ERROR: cannot find type `Set` in this scope; ERROR: cannot find value `Set` in this scope. Build/test controls: edition:2015.
