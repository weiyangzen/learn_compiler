# Research: sources/rust/tests/ui/did_you_mean/dont-suggest-doc-hidden-fields.rs

## Purpose
Exercises a focused parser, resolver, or type-checker did-you-mean diagnostic and its suggestions. In-file comments add: Regression test for issue #93210. We want to list the field `hello` despite being marked

## Important APIs/Data Structures
Primary Rust items: `struct A`, `struct C`, `fn main`. Important attributes: `#[derive(Default)]`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; `for` loops participate in pattern, iterator, or drop-scope checks.

## Dependencies
Compiletest directives: aux-crate:doc_hidden_fields=doc-hidden-fields.rs; edition: 2021.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Suggestion ranking can change when name resolution, type inference, or import visibility rules are adjusted.

## Test/Build Signals
Expected diagnostic annotations: ERROR=3, NOTE=6. Representative annotations: ERROR: no field `hey` on type `A`; NOTE: unknown field; NOTE: available fields are: `hello`, `bye`; ERROR: no field `hey` on type `B`. Build/test controls: edition: 2021.
