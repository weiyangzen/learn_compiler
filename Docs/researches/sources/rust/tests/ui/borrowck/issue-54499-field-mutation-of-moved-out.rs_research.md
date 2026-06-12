# Research: sources/rust/tests/ui/borrowck/issue-54499-field-mutation-of-moved-out.rs

## Purpose
`sources/rust/tests/ui/borrowck/issue-54499-field-mutation-of-moved-out.rs` is a compile-fail UI test with inline expected diagnostics for move analysis and diagnostics for moved values. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior.

## Important APIs/Data Structures
- Local functions and entry points: `main`.
- Local data structures and aliases: `S`, `Tpair`, `Spair`, `Tuple`.
- Inline diagnostic annotations (`//~`) are part of the test contract and bind errors, warnings, helps, or notes to nearby spans.

## Control Flow
`main` is the top-level driver; it constructs the local values, invokes helper functions, and either reaches the assertions for run-pass coverage or intentionally reaches annotated compile-time failures. Borrowck-sensitive operations are arranged so the MIR borrow checker must reason about the lifetime of loans, moves, reborrows, drop scopes, or initialization state at each statement boundary. Expected diagnostics include 9 distinct annotated message pattern(s), so diagnostic wording and span placement are part of the observable flow.

## Dependencies
no external crate imports; the test is mostly self-contained Rust code; crate attributes: `#![warn(unused)]`.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file integrates with MIR borrow checking, region inference, move-path analysis, definite-initialization tracking, and diagnostic suggestion code.

## Risks
- Inline diagnostics can become stale when compiler wording, primary spans, or suggestion labels change even if the semantic behavior is still correct.
- Small edits can change MIR drop scopes or non-lexical lifetime regions, accidentally turning the test from a borrowck regression into a parser/typeck failure or a false pass.

## Test/Build Signals
- Compiletest infers the expected outcome from inline annotations and default UI-test behavior.
- Expected diagnostic patterns: `assign to part of moved value: `t` [E0382]`, `cannot assign to `t.0`, as `t` is not declared as mutable [E0594]`, `cannot assign to `t.1`, as `t` is not declared as mutable [E0594]`, `assign to part of moved value: `u` [E0382]`, `cannot assign to `u.0`, as `u` is not declared as mutable [E0594]`.
- The file has no `//@` directives, so the surrounding UI test defaults carry the build behavior.
