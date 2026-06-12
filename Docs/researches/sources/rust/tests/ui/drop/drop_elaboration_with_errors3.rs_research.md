# Research: sources/rust/tests/ui/drop/drop_elaboration_with_errors3.rs

## Purpose
Exercises drop checking, drop elaboration, destructor ordering, and explicit destructor-call diagnostics. In-file comments add: Regression test for #135668 Removing the below line makes it correctly error on both stable and beta

## Important APIs/Data Structures
Primary Rust items: `fn foo`, `fn create_task`, `fn documentation`, `fn bind`, `trait FilterBase`, `fn main`, `impl FilterBase for F where F: Fn() -> R, // Removing the below line makes it correctly error on both stable and beta R: Future, // Removing the below line makes it ICE on both stable and beta R: Send, // Removing the above two bounds makes it ICE on stable but correctly error on beta`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; `for` loops participate in pattern, iterator, or drop-scope checks.

## Dependencies
Compiletest directives: edition: 2021. Source-level dependencies: use std::future::Future.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. MIR drop elaboration, temporary lifetime rules, and edition-specific drop scopes can change observable behavior.

## Test/Build Signals
Expected diagnostic annotations: ERROR=1. Representative annotations: ERROR: bonjour. Build/test controls: edition: 2021.
