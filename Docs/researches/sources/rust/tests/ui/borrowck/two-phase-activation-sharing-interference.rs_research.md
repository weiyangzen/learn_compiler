# Research: sources/rust/tests/ui/borrowck/two-phase-activation-sharing-interference.rs

## Purpose
`sources/rust/tests/ui/borrowck/two-phase-activation-sharing-interference.rs` is a Rust UI test whose success mode is inferred from its directives and inline annotations for two-phase mutable borrow reservation and activation behavior. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior. The source comment states: "The following revisions are disabled due to missing support from two-phase beyond autorefs"

## Important APIs/Data Structures
- Local functions and entry points: `read`, `ok`, `not_ok`, `should_be_ok_with_nll`, `should_also_eventually_be_ok_with_nll`, `main`.
- Local data structures and aliases: No local structs/enums/traits/unions are declared.

## Control Flow
`main` is the top-level driver; it constructs the local values, invokes helper functions, and either reaches the assertions for run-pass coverage or intentionally reaches annotated compile-time failures. Borrowck-sensitive operations are arranged so the MIR borrow checker must reason about the lifetime of loans, moves, reborrows, drop scopes, or initialization state at each statement boundary.

## Dependencies
no external crate imports; the test is mostly self-contained Rust code; crate attributes: `#![allow(dead_code)]`.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file integrates with MIR borrow checking, region inference, move-path analysis, definite-initialization tracking, and diagnostic suggestion code. Directives present here: `revisions: nll_target`, `unused-revision-names: nll_beyond`, `[nll_beyond] compile-flags: -Z two-phase-beyond-autoref`. Revision-specific expectations are encoded for `nll_target`.

## Risks
- Small edits can change MIR drop scopes or non-lexical lifetime regions, accidentally turning the test from a borrowck regression into a parser/typeck failure or a false pass.

## Test/Build Signals
- Compiletest infers the expected outcome from inline annotations and default UI-test behavior.
- No inline error annotations are present; success is signaled by clean checking, building, or execution.
- Revisions: `nll_target`.
