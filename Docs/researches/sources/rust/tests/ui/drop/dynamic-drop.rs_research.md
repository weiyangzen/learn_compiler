# Research: sources/rust/tests/ui/drop/dynamic-drop.rs

## Purpose
Exercises drop checking, drop elaboration, destructor ordering, and explicit destructor-call diagnostics.

## Important APIs/Data Structures
Primary Rust items: `struct InjectedFailure`, `struct Allocator`, `struct Ptr`, `fn dynamic_init`, `fn dynamic_drop`, `struct TwoPtrs`, `fn struct_dynamic_drop`, `fn field_assignment`, `fn assignment2`, `fn assignment1`, `union Boxy`, `fn union1`, ... . Important attributes: `#[allow(dead_code)]`, `#[allow(unreachable_code)]`, `#[allow(irrefutable_let_patterns)]`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; the test is expected to compile and run successfully; `match` arms drive pattern or type-checking coverage; `if let` paths test pattern matching and temporary/drop scopes; `for` loops participate in pattern, iterator, or drop-scope checks; custom `Drop` implementations record or provoke destructor behavior.

## Dependencies
Compiletest directives: edition:2015..2021; run-pass; needs-unwind; ignore-backends: gcc. Source-level dependencies: use std::cell::{Cell, RefCell}; use std::mem::ManuallyDrop; use std::ops::Coroutine; use std::panic; use std::pin::Pin.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
MIR drop elaboration, temporary lifetime rules, and edition-specific drop scopes can change observable behavior.

## Test/Build Signals
There are no inline `//~` diagnostic annotations in this source; success is inferred from compiletest directives or downstream use. Build/test controls: edition:2015..2021; run-pass.
