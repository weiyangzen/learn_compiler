# Research: sources/rust/tests/ui/borrowck/issue-87456-point-to-closure.rs

## Purpose
`sources/rust/tests/ui/borrowck/issue-87456-point-to-closure.rs` is a compile-fail UI test with inline expected diagnostics for closure capture, escaping-borrow, and upvar lifetime analysis. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior. The source comment states: "Regression test for #87456."

## Important APIs/Data Structures
- Local functions and entry points: `take_mut`, `main`.
- Local data structures and aliases: No local structs/enums/traits/unions are declared.
- Inline diagnostic annotations (`//~`) are part of the test contract and bind errors, warnings, helps, or notes to nearby spans.

## Control Flow
`main` is the top-level driver; it constructs the local values, invokes helper functions, and either reaches the assertions for run-pass coverage or intentionally reaches annotated compile-time failures. Borrowck-sensitive operations are arranged so the MIR borrow checker must reason about the lifetime of loans, moves, reborrows, drop scopes, or initialization state at each statement boundary. Expected diagnostics include 4 distinct annotated message pattern(s), so diagnostic wording and span placement are part of the observable flow.

## Dependencies
no external crate imports; the test is mostly self-contained Rust code.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file integrates with MIR borrow checking, region inference, move-path analysis, definite-initialization tracking, and diagnostic suggestion code.

## Risks
- Inline diagnostics can become stale when compiler wording, primary spans, or suggestion labels change even if the semantic behavior is still correct.
- Small edits can change MIR drop scopes or non-lexical lifetime regions, accidentally turning the test from a borrowck regression into a parser/typeck failure or a false pass.

## Test/Build Signals
- Compiletest infers the expected outcome from inline annotations and default UI-test behavior.
- Expected diagnostic patterns: `: captured outer variable`, `: captured by this `FnMut` closure`, `: cannot move out of `val`, a captured variable in an `FnMut` closure [E0507]`, `: move occurs because`.
- The file has no `//@` directives, so the surrounding UI test defaults carry the build behavior.
