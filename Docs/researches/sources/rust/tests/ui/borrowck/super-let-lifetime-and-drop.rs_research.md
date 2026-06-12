# Research: sources/rust/tests/ui/borrowck/super-let-lifetime-and-drop.rs

## Purpose
`sources/rust/tests/ui/borrowck/super-let-lifetime-and-drop.rs` is a Rust UI test whose success mode is inferred from its directives and inline annotations for region inference and lifetime outlives checking. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior. The source comment states: "Check in two ways:"

## Important APIs/Data Structures
- Local functions and entry points: `drop`, `extended_variable`, `extended_temporary`, `non_extended`, `non_extended_in_expression`, `match_arm`, `if_body`, `else_body`, `without_initializer`, `assignment`, `mutable`, `multiple_levels`, plus 4 more.
- Local data structures and aliases: `DropMe`.
- Local/test macros invoked: `pin`, `unreachable`.

## Control Flow
`main` is the top-level driver; it constructs the local values, invokes helper functions, and either reaches the assertions for run-pass coverage or intentionally reaches annotated compile-time failures. Borrowck-sensitive operations are arranged so the MIR borrow checker must reason about the lifetime of loans, moves, reborrows, drop scopes, or initialization state at each statement boundary.

## Dependencies
imported crates/modules: `std::convert::identity`; feature gates: `super_let`.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file integrates with MIR borrow checking, region inference, move-path analysis, definite-initialization tracking, and diagnostic suggestion code. Directives present here: `revisions: runtime borrowck`, `[runtime] run-pass`, `[borrowck] check-fail`. Revision-specific expectations are encoded for `runtime borrowck`.

## Risks
- Small edits can change MIR drop scopes or non-lexical lifetime regions, accidentally turning the test from a borrowck regression into a parser/typeck failure or a false pass.

## Test/Build Signals
- Compiletest infers the expected outcome from inline annotations and default UI-test behavior.
- No inline error annotations are present; success is signaled by clean checking, building, or execution.
- Revisions: `runtime borrowck`.
