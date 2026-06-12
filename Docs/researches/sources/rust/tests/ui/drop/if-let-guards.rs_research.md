# Research: sources/rust/tests/ui/drop/if-let-guards.rs

## Purpose
Exercises drop checking, drop elaboration, destructor ordering, and explicit destructor-call diagnostics. In-file comments add: ! Tests drop order for `if let` guard bindings and temporaries. This is for behavior specific to ! `match` expressions, whereas `tests/ui/drop/drop-order-comparisons.rs` compares `let` chains in

## Important APIs/Data Structures
Primary Rust items: `fn main`, `struct DropOrder`, `struct LogDrop`, `fn assert_drop_order`, `impl DropOrder`, `impl Drop for LogDrop<'o>`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; the test is expected to compile and run successfully; `match` arms drive pattern or type-checking coverage; `if let` paths test pattern matching and temporary/drop scopes; `for` loops participate in pattern, iterator, or drop-scope checks; custom `Drop` implementations record or provoke destructor behavior.

## Dependencies
Compiletest directives: revisions: e2021 e2024; [e2021] edition: 2021; [e2024] edition: 2024; run-pass. Source-level dependencies: use core::{cell::RefCell, ops::Drop}.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
MIR drop elaboration, temporary lifetime rules, and edition-specific drop scopes can change observable behavior.

## Test/Build Signals
There are no inline `//~` diagnostic annotations in this source; success is inferred from compiletest directives or downstream use. Build/test controls: revisions: e2021 e2024; [e2021] edition: 2021; [e2024] edition: 2024; run-pass.
