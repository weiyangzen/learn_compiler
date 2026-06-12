# Research: sources/rust/tests/ui/borrowck/issue-52967-edition-2018-needs-two-phase-borrows.rs

## Purpose
`sources/rust/tests/ui/borrowck/issue-52967-edition-2018-needs-two-phase-borrows.rs` is a run-pass test that must compile and execute successfully for two-phase mutable borrow reservation and activation behavior. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior. The source comment states: "This is a regression test for #52967, where we discovered that in"

## Important APIs/Data Structures
- Local functions and entry points: `the_bug`, `main`.
- Local data structures and aliases: No local structs/enums/traits/unions are declared.

## Control Flow
`main` is the top-level driver; it constructs the local values, invokes helper functions, and either reaches the assertions for run-pass coverage or intentionally reaches annotated compile-time failures. Borrowck-sensitive operations are arranged so the MIR borrow checker must reason about the lifetime of loans, moves, reborrows, drop scopes, or initialization state at each statement boundary.

## Dependencies
no external crate imports; the test is mostly self-contained Rust code.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file integrates with MIR borrow checking, region inference, move-path analysis, definite-initialization tracking, and diagnostic suggestion code. Directives present here: `revisions: edition2015 edition2018`, `[edition2018]edition:2018`, `run-pass`. Revision-specific expectations are encoded for `edition2015 edition2018`.

## Risks
- Small edits can change MIR drop scopes or non-lexical lifetime regions, accidentally turning the test from a borrowck regression into a parser/typeck failure or a false pass.

## Test/Build Signals
- Compiletest mode/directives: `run-pass`.
- No inline error annotations are present; success is signaled by clean checking, building, or execution.
- Revisions: `edition2015 edition2018`.
