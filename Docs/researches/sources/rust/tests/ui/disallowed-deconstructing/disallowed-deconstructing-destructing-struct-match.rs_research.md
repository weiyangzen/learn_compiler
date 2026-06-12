# Research: sources/rust/tests/ui/disallowed-deconstructing/disallowed-deconstructing-destructing-struct-match.rs

## Purpose
Exercises diagnostics for disallowed deconstruction of structs in patterns.

## Important APIs/Data Structures
Primary Rust items: `struct X`, `fn main`, `impl Drop for X`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; `match` arms drive pattern or type-checking coverage; `for` loops participate in pattern, iterator, or drop-scope checks; custom `Drop` implementations record or provoke destructor behavior.

## Dependencies
Compiletest directives: run-rustfix.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability.

## Test/Build Signals
Expected diagnostic annotations: ERROR=1. Representative annotations: ERROR: cannot move out of type `X`, which implements the `Drop` trait.
