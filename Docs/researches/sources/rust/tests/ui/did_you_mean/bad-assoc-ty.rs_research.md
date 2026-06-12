# Research: sources/rust/tests/ui/did_you_mean/bad-assoc-ty.rs

## Purpose
Exercises a focused parser, resolver, or type-checker did-you-mean diagnostic and its suggestions. In-file comments add: Qualified paths cannot appear in bounds, so the recovery should apply to the whole sum and not `(Send)`.

## Important APIs/Data Structures
Primary Rust items: `type A`, `type B`, `type C`, `type D`, `type E`, `type F`, `type G`, `type H`, `macro_rules! ty`, `type J`, `type I`, `trait K`, ... .

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; `for` loops participate in pattern, iterator, or drop-scope checks; macros or procedural macros are part of the diagnostic surface.

## Dependencies
Compiletest directives: revisions: edition2015 edition2021; [edition2015] edition:2015; [edition2021] edition:2021.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Suggestion ranking can change when name resolution, type inference, or import visibility rules are adjusted.

## Test/Build Signals
Expected diagnostic annotations: ERROR=29. Representative annotations: ERROR: missing angle brackets in associated item path; ERROR: ambiguous associated type; ERROR: missing angle brackets in associated item path; ERROR: ambiguous associated type. Build/test controls: revisions: edition2015 edition2021; [edition2015] edition:2015; [edition2021] edition:2021.
