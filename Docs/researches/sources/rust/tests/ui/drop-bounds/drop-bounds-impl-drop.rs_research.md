# Research: sources/rust/tests/ui/drop-bounds/drop-bounds-impl-drop.rs

## Purpose
Exercises diagnostics around `Drop` bounds and invalid assumptions about destructor availability. In-file comments add: As a special exemption, `impl Drop` in the return position raises no error. This allows a convenient way to return an unnamed drop guard.

## Important APIs/Data Structures
Primary Rust items: `fn unnameable_type`, `fn main`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; the test is expected to compile and run successfully; `for` loops participate in pattern, iterator, or drop-scope checks; custom `Drop` implementations record or provoke destructor behavior.

## Dependencies
Compiletest directives: run-pass.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
MIR drop elaboration, temporary lifetime rules, and edition-specific drop scopes can change observable behavior.

## Test/Build Signals
There are no inline `//~` diagnostic annotations in this source; success is inferred from compiletest directives or downstream use. Build/test controls: run-pass.
