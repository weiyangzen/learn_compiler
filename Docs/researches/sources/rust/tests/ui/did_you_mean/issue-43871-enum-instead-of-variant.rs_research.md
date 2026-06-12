# Research: sources/rust/tests/ui/did_you_mean/issue-43871-enum-instead-of-variant.rs

## Purpose
Exercises a focused parser, resolver, or type-checker did-you-mean diagnostic and its suggestions.

## Important APIs/Data Structures
Primary Rust items: `enum Example`, `enum Void`, `enum ManyVariants`, `fn result_test`, `fn main`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; `if let` paths test pattern matching and temporary/drop scopes.

## Dependencies
The file integrates directly with the UI test harness through its path, source annotations, and matching expected-output files.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Suggestion ranking can change when name resolution, type inference, or import visibility rules are adjusted.

## Test/Build Signals
Expected diagnostic annotations: ERROR=5. Representative annotations: ERROR: expected function, tuple struct or tuple variant, found enum; ERROR: expected tuple struct or tuple variant, found enum; ERROR: expected tuple struct or tuple variant, found enum; ERROR: expected function, tuple struct or tuple variant, found enum.
