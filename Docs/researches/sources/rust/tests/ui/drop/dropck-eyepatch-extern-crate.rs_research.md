# Research: sources/rust/tests/ui/drop/dropck-eyepatch-extern-crate.rs

## Purpose
Exercises drop checking, drop elaboration, destructor ordering, and explicit destructor-call diagnostics. In-file comments add: No error: sufficiently long-lived state can be referenced in dtors No error: Drop impl asserts .1 (A and &'a _) are not accessed

## Important APIs/Data Structures
Primary Rust items: `fn main`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; the test is expected to compile and run successfully; `for` loops participate in pattern, iterator, or drop-scope checks; custom `Drop` implementations record or provoke destructor behavior.

## Dependencies
Compiletest directives: run-pass; aux-build:dropck_eyepatch_extern_crate.rs. Source-level dependencies: compiletest: aux-build:dropck_eyepatch_extern_crate.rs; extern crate dropck_eyepatch_extern_crate as other; use other::{Dt,Dr,Pt,Pr,St,Sr}; use std::cell::RefCell.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
MIR drop elaboration, temporary lifetime rules, and edition-specific drop scopes can change observable behavior. The test depends on auxiliary crate build order and metadata being visible to the downstream test.

## Test/Build Signals
There are no inline `//~` diagnostic annotations in this source; success is inferred from compiletest directives or downstream use. Build/test controls: run-pass; aux-build:dropck_eyepatch_extern_crate.rs.
