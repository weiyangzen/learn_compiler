# Research: sources/rust/tests/ui/borrowck/unboxed-closures-move-upvar-from-non-once-ref-closure.rs

## Purpose
`sources/rust/tests/ui/borrowck/unboxed-closures-move-upvar-from-non-once-ref-closure.rs` is a compile-fail UI test with inline expected diagnostics for closure capture, escaping-borrow, and upvar lifetime analysis. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior. The source comment states: "Test that a by-ref `FnMut` closure gets an error when it tries to"

## Important APIs/Data Structures
- Local functions and entry points: `call`, `main`.
- Local data structures and aliases: No local structs/enums/traits/unions are declared.
- Local/test macros invoked: `vec`.
- Inline diagnostic annotations (`//~`) are part of the test contract and bind errors, warnings, helps, or notes to nearby spans.

## Control Flow
`main` is the top-level driver; it constructs the local values, invokes helper functions, and either reaches the assertions for run-pass coverage or intentionally reaches annotated compile-time failures. Borrowck-sensitive operations are arranged so the MIR borrow checker must reason about the lifetime of loans, moves, reborrows, drop scopes, or initialization state at each statement boundary. Expected diagnostics include 1 distinct annotated message pattern(s), so diagnostic wording and span placement are part of the observable flow.

## Dependencies
no external crate imports; the test is mostly self-contained Rust code.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file integrates with MIR borrow checking, region inference, move-path analysis, definite-initialization tracking, and diagnostic suggestion code. Directives present here: `run-rustfix`.

## Risks
- Inline diagnostics can become stale when compiler wording, primary spans, or suggestion labels change even if the semantic behavior is still correct.
- Small edits can change MIR drop scopes or non-lexical lifetime regions, accidentally turning the test from a borrowck regression into a parser/typeck failure or a false pass.

## Test/Build Signals
- Compiletest mode/directives: `run-rustfix`.
- Expected diagnostic patterns: `cannot move out of `y`, a captured variable in an `Fn` closure`.
