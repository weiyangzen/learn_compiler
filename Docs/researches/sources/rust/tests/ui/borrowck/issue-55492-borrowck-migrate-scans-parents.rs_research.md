# Research: sources/rust/tests/ui/borrowck/issue-55492-borrowck-migrate-scans-parents.rs

## Purpose
`sources/rust/tests/ui/borrowck/issue-55492-borrowck-migrate-scans-parents.rs` is a compile-fail UI test with inline expected diagnostics for MIR borrow checking and ownership diagnostics. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior. The source comment states: "rust-lang/rust#55492: errors detected during MIR-borrowck's"

## Important APIs/Data Structures
- Local functions and entry points: `e`, `ee`, `capture_assign_whole`, `capture_assign_part`, `capture_reborrow_whole`, `capture_reborrow_part`, `main`.
- Local data structures and aliases: No local structs/enums/traits/unions are declared.
- Constants/statics: `Y`, `Z`, `X`.
- Inline diagnostic annotations (`//~`) are part of the test contract and bind errors, warnings, helps, or notes to nearby spans.

## Control Flow
`main` is the top-level driver; it constructs the local values, invokes helper functions, and either reaches the assertions for run-pass coverage or intentionally reaches annotated compile-time failures. Borrowck-sensitive operations are arranged so the MIR borrow checker must reason about the lifetime of loans, moves, reborrows, drop scopes, or initialization state at each statement boundary. Expected diagnostics include 1 distinct annotated message pattern(s), so diagnostic wording and span placement are part of the observable flow.

## Dependencies
no external crate imports; the test is mostly self-contained Rust code.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file integrates with MIR borrow checking, region inference, move-path analysis, definite-initialization tracking, and diagnostic suggestion code. Directives present here: `edition:2015..2021`.

## Risks
- Inline diagnostics can become stale when compiler wording, primary spans, or suggestion labels change even if the semantic behavior is still correct.
- Small edits can change MIR drop scopes or non-lexical lifetime regions, accidentally turning the test from a borrowck regression into a parser/typeck failure or a false pass.

## Test/Build Signals
- Compiletest infers the expected outcome from inline annotations and default UI-test behavior.
- Expected diagnostic patterns: `is not declared as mutable`.
- Edition: `2015..2021`.
