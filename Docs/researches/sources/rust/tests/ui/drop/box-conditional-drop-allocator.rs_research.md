# Research: sources/rust/tests/ui/drop/box-conditional-drop-allocator.rs

## Purpose
Exercises drop checking, drop elaboration, destructor ordering, and explicit destructor-call diagnostics. In-file comments add: Regression test for #131082. Testing that the allocator of a Box is dropped in conditional drops

## Important APIs/Data Structures
Primary Rust items: `struct DropCheckingAllocator`, `struct HasDrop`, `fn main`, `impl Drop for DropCheckingAllocator<'_>`, `impl Drop for HasDrop`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; the test is expected to compile and run successfully; `for` loops participate in pattern, iterator, or drop-scope checks; custom `Drop` implementations record or provoke destructor behavior.

## Dependencies
Compiletest directives: run-pass. Source-level dependencies: use std::alloc::{AllocError, Allocator, Global, Layout}; use std::cell::Cell; use std::ptr::NonNull.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
MIR drop elaboration, temporary lifetime rules, and edition-specific drop scopes can change observable behavior.

## Test/Build Signals
There are no inline `//~` diagnostic annotations in this source; success is inferred from compiletest directives or downstream use. Build/test controls: run-pass.
