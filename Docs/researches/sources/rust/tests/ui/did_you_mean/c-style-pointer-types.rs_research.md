# Research: sources/rust/tests/ui/did_you_mean/c-style-pointer-types.rs

## Purpose
Exercises a focused parser, resolver, or type-checker did-you-mean diagnostic and its suggestions.

## Important APIs/Data Structures
Primary Rust items: `const P1`, `const P2`, `const P3`, `const P4`, `const P5`, `const P6`, `const P7`, `const P8`, `fn func1`, `fn func2`, `fn func3`, `fn func4`, ... .

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics.

## Dependencies
Compiletest directives: run-rustfix.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Suggestion ranking can change when name resolution, type inference, or import visibility rules are adjusted.

## Test/Build Signals
Expected diagnostic annotations: ERROR=25, HELP=25. Representative annotations: ERROR: : raw pointer types must be written as `*const T`; HELP: : put the `*` before `const`; ERROR: : raw pointer types must be written as `*mut T`; HELP: : put the `*` before `mut`.
