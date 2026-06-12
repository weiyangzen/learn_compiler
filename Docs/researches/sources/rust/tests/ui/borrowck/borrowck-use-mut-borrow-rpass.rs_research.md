# Research: sources/rust/tests/ui/borrowck/borrowck-use-mut-borrow-rpass.rs

## Purpose
`sources/rust/tests/ui/borrowck/borrowck-use-mut-borrow-rpass.rs` is a run-pass test that must compile and execute successfully for mutable and shared borrow conflict detection. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior.

## Important APIs/Data Structures
- Local functions and entry points: `field_copy_after_field_borrow`, `fu_field_copy_after_field_borrow`, `field_deref_after_field_borrow`, `field_move_after_field_borrow`, `fu_field_move_after_field_borrow`, `main`.
- Local data structures and aliases: `A`.

## Control Flow
`main` is the top-level driver; it constructs the local values, invokes helper functions, and either reaches the assertions for run-pass coverage or intentionally reaches annotated compile-time failures. Borrowck-sensitive operations are arranged so the MIR borrow checker must reason about the lifetime of loans, moves, reborrows, drop scopes, or initialization state at each statement boundary.

## Dependencies
no external crate imports; the test is mostly self-contained Rust code; crate attributes: `#![allow(dropping_copy_types)]`.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file integrates with MIR borrow checking, region inference, move-path analysis, definite-initialization tracking, and diagnostic suggestion code. Directives present here: `run-pass`.

## Risks
- Small edits can change MIR drop scopes or non-lexical lifetime regions, accidentally turning the test from a borrowck regression into a parser/typeck failure or a false pass.

## Test/Build Signals
- Compiletest mode/directives: `run-pass`.
- No inline error annotations are present; success is signaled by clean checking, building, or execution.
