# Research: sources/rust/tests/ui/drop/drop-foreign-fundamental.rs

## Purpose
Exercises drop checking, drop elaboration, destructor ordering, and explicit destructor-call diagnostics.

## Important APIs/Data Structures
Primary Rust items: `struct Whatever`, `struct A`, `fn main`, `impl Deref for Whatever<T>`, `impl Drop for Pin<Whatever<A>>`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; `for` loops participate in pattern, iterator, or drop-scope checks; custom `Drop` implementations record or provoke destructor behavior.

## Dependencies
Source-level dependencies: use std::ops::Deref; use std::pin::Pin.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. MIR drop elaboration, temporary lifetime rules, and edition-specific drop scopes can change observable behavior.

## Test/Build Signals
Expected diagnostic annotations: ERROR=1. Representative annotations: ERROR: the `Drop` trait may only be implemented for local structs, enums, and unions.
