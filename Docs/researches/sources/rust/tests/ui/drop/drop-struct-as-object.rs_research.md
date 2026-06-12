# Research: sources/rust/tests/ui/drop/drop-struct-as-object.rs

## Purpose
Exercises drop checking, drop elaboration, destructor ordering, and explicit destructor-call diagnostics. In-file comments add: Test that destructor on a struct runs successfully after the struct is boxed and converted to an object.

## Important APIs/Data Structures
Primary Rust items: `static mut`, `struct Cat`, `trait Dummy`, `fn main`, `impl Dummy for Cat`, `impl Drop for Cat`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; the test is expected to compile and run successfully; annotated source lines intentionally trigger compiler diagnostics; `for` loops participate in pattern, iterator, or drop-scope checks; custom `Drop` implementations record or provoke destructor behavior.

## Dependencies
Compiletest directives: run-pass.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. MIR drop elaboration, temporary lifetime rules, and edition-specific drop scopes can change observable behavior.

## Test/Build Signals
Expected diagnostic annotations: WARN=1. Representative annotations: WARN: method `get` is never used. Build/test controls: run-pass.
