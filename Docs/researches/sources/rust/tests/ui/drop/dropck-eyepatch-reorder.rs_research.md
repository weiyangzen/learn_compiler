# Research: sources/rust/tests/ui/drop/dropck-eyepatch-reorder.rs

## Purpose
Exercises drop checking, drop elaboration, destructor ordering, and explicit destructor-call diagnostics. In-file comments add: The point of this test is to test uses of `#[may_dangle]` attribute where the formal declaration order (in the impl generics) does not

## Important APIs/Data Structures
Primary Rust items: `trait Foo`, `struct Dt`, `struct Dr`, `struct Pt`, `struct Pr`, `struct St`, `struct Sr`, `fn main`, `impl Drop for Dt<A>`, `impl Drop for Dr<'a, B>`. Important attributes: `#[allow(dead_code)]`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; the test is expected to compile and run successfully; `match` arms drive pattern or type-checking coverage; `for` loops participate in pattern, iterator, or drop-scope checks; custom `Drop` implementations record or provoke destructor behavior.

## Dependencies
Compiletest directives: run-pass. Source-level dependencies: use std::cell::RefCell.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
MIR drop elaboration, temporary lifetime rules, and edition-specific drop scopes can change observable behavior.

## Test/Build Signals
There are no inline `//~` diagnostic annotations in this source; success is inferred from compiletest directives or downstream use. Build/test controls: run-pass.
