# Research: sources/rust/tests/ui/drop/field-replace-in-struct-with-drop.rs

## Purpose
Exercises drop checking, drop elaboration, destructor ordering, and explicit destructor-call diagnostics. In-file comments add: ! Circa 2016-06-05, `fn inline` below issued an ! erroneous warning from the elaborate_drops pass about moving out of

## Important APIs/Data Structures
Primary Rust items: `struct Foo`, `fn test_inline_replacement`, `fn test_outline_replacement`, `fn main`, `impl Drop for Foo`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; `for` loops participate in pattern, iterator, or drop-scope checks; custom `Drop` implementations record or provoke destructor behavior.

## Dependencies
Compiletest directives: check-pass.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
MIR drop elaboration, temporary lifetime rules, and edition-specific drop scopes can change observable behavior.

## Test/Build Signals
There are no inline `//~` diagnostic annotations in this source; success is inferred from compiletest directives or downstream use. Build/test controls: check-pass.
