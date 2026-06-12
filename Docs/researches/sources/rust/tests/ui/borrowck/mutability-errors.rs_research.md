# Research: sources/rust/tests/ui/borrowck/mutability-errors.rs

## Purpose
`sources/rust/tests/ui/borrowck/mutability-errors.rs` is a compile-fail UI test with inline expected diagnostics for MIR borrow checking and ownership diagnostics. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior. The source comment states: "All the possible mutability error cases."

## Important APIs/Data Structures
- Local functions and entry points: `named_ref`, `unnamed_ref`, `named_ptr`, `unnamed_ptr`, `fn_ref`, `ref_closure`, `imm_local`, `imm_capture`, `imm_static`, `main`.
- Local data structures and aliases: `MakeRef`, `MakePtr`.
- Constants/statics: `X`.
- Inline diagnostic annotations (`//~`) are part of the test contract and bind errors, warnings, helps, or notes to nearby spans.

## Control Flow
`main` is the top-level driver; it constructs the local values, invokes helper functions, and either reaches the assertions for run-pass coverage or intentionally reaches annotated compile-time failures. Borrowck-sensitive operations are arranged so the MIR borrow checker must reason about the lifetime of loans, moves, reborrows, drop scopes, or initialization state at each statement boundary. Expected diagnostics include 11 distinct annotated message pattern(s), so diagnostic wording and span placement are part of the observable flow.

## Dependencies
no external crate imports; the test is mostly self-contained Rust code; crate attributes: `#![allow(unused)]`.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file integrates with MIR borrow checking, region inference, move-path analysis, definite-initialization tracking, and diagnostic suggestion code.

## Risks
- Inline diagnostics can become stale when compiler wording, primary spans, or suggestion labels change even if the semantic behavior is still correct.
- Small edits can change MIR drop scopes or non-lexical lifetime regions, accidentally turning the test from a borrowck regression into a parser/typeck failure or a false pass.

## Test/Build Signals
- Compiletest infers the expected outcome from inline annotations and default UI-test behavior.
- Expected diagnostic patterns: `x.0 = 1; //~ ERROR`, `&mut x.0; //~ ERROR`, `f().0 = 1; //~ ERROR`, `&mut f().0; //~ ERROR`, `(*x).0 = 1; //~ ERROR`.
- The file has no `//@` directives, so the surrounding UI test defaults carry the build behavior.
