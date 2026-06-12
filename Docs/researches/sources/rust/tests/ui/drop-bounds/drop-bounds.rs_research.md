# Research: sources/rust/tests/ui/drop-bounds/drop-bounds.rs

## Purpose
Exercises diagnostics around `Drop` bounds and invalid assumptions about destructor availability.

## Important APIs/Data Structures
Primary Rust items: `fn foo`, `fn bar`, `fn baz`, `struct Foo`, `struct Bar`, `trait Baz`, `fn main`, `impl Baz for T`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; `for` loops participate in pattern, iterator, or drop-scope checks; custom `Drop` implementations record or provoke destructor behavior.

## Dependencies
The file integrates directly with the UI test harness through its path, source annotations, and matching expected-output files.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. MIR drop elaboration, temporary lifetime rules, and edition-specific drop scopes can change observable behavior.

## Test/Build Signals
Expected diagnostic annotations: ERROR=7.
