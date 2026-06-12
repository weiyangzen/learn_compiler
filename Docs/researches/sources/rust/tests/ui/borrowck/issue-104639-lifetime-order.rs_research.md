# Research: sources/rust/tests/ui/borrowck/issue-104639-lifetime-order.rs

## Purpose
`sources/rust/tests/ui/borrowck/issue-104639-lifetime-order.rs` is a check-pass test that must type-check without emitting diagnostics for region inference and lifetime outlives checking. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior.

## Important APIs/Data Structures
- Local functions and entry points: `fail`, `pass`, `pass2`, `pass3`, `main`.
- Local data structures and aliases: No local structs/enums/traits/unions are declared.

## Control Flow
`main` is the top-level driver; it constructs the local values, invokes helper functions, and either reaches the assertions for run-pass coverage or intentionally reaches annotated compile-time failures. Borrowck-sensitive operations are arranged so the MIR borrow checker must reason about the lifetime of loans, moves, reborrows, drop scopes, or initialization state at each statement boundary.

## Dependencies
no external crate imports; the test is mostly self-contained Rust code; crate attributes: `#![allow(dead_code)]`.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file integrates with MIR borrow checking, region inference, move-path analysis, definite-initialization tracking, and diagnostic suggestion code. Directives present here: `edition:2018`, `check-pass`.

## Risks
- Small edits can change MIR drop scopes or non-lexical lifetime regions, accidentally turning the test from a borrowck regression into a parser/typeck failure or a false pass.

## Test/Build Signals
- Compiletest mode/directives: `check-pass`.
- No inline error annotations are present; success is signaled by clean checking, building, or execution.
- Edition: `2018`.
