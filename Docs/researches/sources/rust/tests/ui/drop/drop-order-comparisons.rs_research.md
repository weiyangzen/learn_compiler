# Research: sources/rust/tests/ui/drop/drop-order-comparisons.rs

## Purpose
Exercises drop checking, drop elaboration, destructor ordering, and explicit destructor-call diagnostics. In-file comments add: N.B. drop-order-comparisons-let-chains.rs is part of this test. It is separate because let chains cannot be parsed before Rust 2024.

## Important APIs/Data Structures
Primary Rust items: `fn t_bindings`, `fn t_tuples`, `fn t_arrays`, `fn t_fncalls`, `fn t_tailexpr_bindings`, `fn t_tailexpr_bindings`, `fn t_tailexpr_tuples`, `fn t_tailexpr_tuples`, `fn t_if_let_then`, `fn t_if_let_then`, `fn t_if_let_else`, `fn t_if_let_else`, ... . Important attributes: `#[allow(unreachable_code)]`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; the test is expected to compile and run successfully; `match` arms drive pattern or type-checking coverage; `if let` paths test pattern matching and temporary/drop scopes; `for` loops participate in pattern, iterator, or drop-scope checks; custom `Drop` implementations record or provoke destructor behavior.

## Dependencies
Compiletest directives: revisions: e2021 e2024; [e2021] edition: 2021; [e2021] run-rustfix; [e2021] rustfix-only-machine-applicable; [e2024] edition: 2024; run-pass. Source-level dependencies: use core::cell::RefCell; use std::collections::HashSet.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
MIR drop elaboration, temporary lifetime rules, and edition-specific drop scopes can change observable behavior.

## Test/Build Signals
There are no inline `//~` diagnostic annotations in this source; success is inferred from compiletest directives or downstream use. Build/test controls: revisions: e2021 e2024; [e2021] edition: 2021; [e2024] edition: 2024; run-pass.
