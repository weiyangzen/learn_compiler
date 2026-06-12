# Research: sources/rust/tests/ui/destructuring-assignment/warn-unused-duplication.rs

## Purpose
Exercises destructuring assignment diagnostics for tuple structs, variants, and invalid assignment left-hand sides. In-file comments add: Assignment occurs left-to-right. However, we emit warnings when this happens, so it is clear that this is happening.

## Important APIs/Data Structures
Primary Rust items: `fn main`, `fn foo`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; the test is expected to compile and run successfully; annotated source lines intentionally trigger compiler diagnostics.

## Dependencies
Compiletest directives: run-pass.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability.

## Test/Build Signals
Expected diagnostic annotations: WARN=1. Representative annotations: WARN: value assigned to `a` is never read. Build/test controls: run-pass.
