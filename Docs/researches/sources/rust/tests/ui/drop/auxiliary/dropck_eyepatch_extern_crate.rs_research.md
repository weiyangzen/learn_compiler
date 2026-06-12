# Research: sources/rust/tests/ui/drop/auxiliary/dropck_eyepatch_extern_crate.rs

## Purpose
Exercises drop checking, drop elaboration, destructor ordering, and explicit destructor-call diagnostics. In-file comments add: The point of this test is to illustrate that the `#[may_dangle]` attribute specifically allows, in the context of a type

## Important APIs/Data Structures
Primary Rust items: `trait Foo`, `struct Dt`, `struct Dr`, `struct Pt`, `struct Pr`, `struct St`, `struct Sr`, `impl Drop for Dt<A>`, `impl Drop for Dr<'a, B>`, `impl Foo for RefCell<String>`, `impl Foo for &'a T`.

## Control Flow
`for` loops participate in pattern, iterator, or drop-scope checks; custom `Drop` implementations record or provoke destructor behavior.

## Dependencies
Source-level dependencies: use std::cell::RefCell. This auxiliary source is consumed by sibling UI tests rather than acting as the primary diagnostic assertion file.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
MIR drop elaboration, temporary lifetime rules, and edition-specific drop scopes can change observable behavior. The test depends on auxiliary crate build order and metadata being visible to the downstream test.

## Test/Build Signals
There are no inline `//~` diagnostic annotations in this source; success is inferred from compiletest directives or downstream use.
