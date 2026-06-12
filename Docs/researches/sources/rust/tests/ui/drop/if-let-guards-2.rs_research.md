# Research: sources/rust/tests/ui/drop/if-let-guards-2.rs

## Purpose
Exercises drop checking, drop elaboration, destructor ordering, and explicit destructor-call diagnostics. In-file comments add: ! This demonstrates a surprising behavior in `if_let_guards`, as ! implemented, that was found by dianne, and also was questioned in

## Important APIs/Data Structures
Primary Rust items: `fn main`, `struct DropOrder`, `struct LogDrop`, `fn assert_drop_order`, `impl DropOrder`, `impl LogDrop<'o>`, `impl Drop for LogDrop<'o>`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; the test is expected to compile and run successfully; `match` arms drive pattern or type-checking coverage; `if let` paths test pattern matching and temporary/drop scopes; `for` loops participate in pattern, iterator, or drop-scope checks; custom `Drop` implementations record or provoke destructor behavior.

## Dependencies
Compiletest directives: run-pass; edition: 2024. Source-level dependencies: use core::{cell::RefCell, ops::Drop}.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
MIR drop elaboration, temporary lifetime rules, and edition-specific drop scopes can change observable behavior.

## Test/Build Signals
There are no inline `//~` diagnostic annotations in this source; success is inferred from compiletest directives or downstream use. Build/test controls: run-pass; edition: 2024.
