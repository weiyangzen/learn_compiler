# Research: sources/rust/tests/ui/did_you_mean/auxiliary/doc-hidden-fields.rs

## Purpose
Exercises a focused parser, resolver, or type-checker did-you-mean diagnostic and its suggestions.

## Important APIs/Data Structures
Primary Rust items: `struct B`. Important attributes: `#[derive(Default)]`.

## Control Flow
compilation proceeds through parsing and semantic analysis until the expected diagnostic or build result is reached.

## Dependencies
This auxiliary source is consumed by sibling UI tests rather than acting as the primary diagnostic assertion file.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Suggestion ranking can change when name resolution, type inference, or import visibility rules are adjusted. The test depends on auxiliary crate build order and metadata being visible to the downstream test.

## Test/Build Signals
There are no inline `//~` diagnostic annotations in this source; success is inferred from compiletest directives or downstream use.
