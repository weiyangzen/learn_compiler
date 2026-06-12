# Research: sources/rust/tests/ui/borrowck/ice-mutability-error-slicing-121807.rs

## Purpose
`sources/rust/tests/ui/borrowck/ice-mutability-error-slicing-121807.rs` is a compile-fail UI test with inline expected diagnostics for MIR borrow checking and ownership diagnostics. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior. The source comment states: "test for ICE #121807 begin <= end (12 <= 11) when slicing 'Self::Assoc<'_>'"

## Important APIs/Data Structures
- Local functions and entry points: `read_word`, `read_dword`, `main`.
- Local data structures and aliases: `ROM`, `MemoryUnit`, `items`, `let`.
- ABI strings exercised in declarations or function items: `C`.
- Inline diagnostic annotations (`//~`) are part of the test contract and bind errors, warnings, helps, or notes to nearby spans.

## Control Flow
`main` is the top-level driver; it constructs the local values, invokes helper functions, and either reaches the assertions for run-pass coverage or intentionally reaches annotated compile-time failures. Borrowck-sensitive operations are arranged so the MIR borrow checker must reason about the lifetime of loans, moves, reborrows, drop scopes, or initialization state at each statement boundary. Expected diagnostics include 6 distinct annotated message pattern(s), so diagnostic wording and span placement are part of the observable flow.

## Dependencies
ABIs under test: `C`.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file integrates with MIR borrow checking, region inference, move-path analysis, definite-initialization tracking, and diagnostic suggestion code. Directives present here: `edition:2015`.

## Risks
- Inline diagnostics can become stale when compiler wording, primary spans, or suggestion labels change even if the semantic behavior is still correct.
- Small edits can change MIR drop scopes or non-lexical lifetime regions, accidentally turning the test from a borrowck regression into a parser/typeck failure or a false pass.

## Test/Build Signals
- Compiletest infers the expected outcome from inline annotations and default UI-test behavior.
- Expected diagnostic patterns: `anonymous parameters are deprecated and will be removed in the next edition`, `this is accepted in the current edition (Rust 2015) but is a hard error in Rust 2018!`, `associated type `Assoc` not found for `Self`, `not all trait items implemented, missing: `read_word`, `use of undeclared lifetime name `'s`.
- Edition: `2015`.
