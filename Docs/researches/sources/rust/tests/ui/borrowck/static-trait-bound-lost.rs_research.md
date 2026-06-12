# Research: sources/rust/tests/ui/borrowck/static-trait-bound-lost.rs

## Purpose
`sources/rust/tests/ui/borrowck/static-trait-bound-lost.rs` is a check-pass test that must type-check without emitting diagnostics for MIR borrow checking and ownership diagnostics. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior. The source comment states: "This test is a reduced version of a bug introduced during work on type-tests for Polonius."

## Important APIs/Data Structures
- Local functions and entry points: `make_builder`, `from_file`, `read_all_rgba_layers_from_file`, `main`.
- Local data structures and aliases: `ReadAllLayers`, `CollectPixels`, `ReadLayers`, `ReadChannels`, `parameter`.
- Local/test macros invoked: `todo`.

## Control Flow
`main` is the top-level driver; it constructs the local values, invokes helper functions, and either reaches the assertions for run-pass coverage or intentionally reaches annotated compile-time failures. Borrowck-sensitive operations are arranged so the MIR borrow checker must reason about the lifetime of loans, moves, reborrows, drop scopes, or initialization state at each statement boundary.

## Dependencies
imported crates/modules: `std::marker::PhantomData`.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file integrates with MIR borrow checking, region inference, move-path analysis, definite-initialization tracking, and diagnostic suggestion code. Directives present here: `check-pass`.

## Risks
- Small edits can change MIR drop scopes or non-lexical lifetime regions, accidentally turning the test from a borrowck regression into a parser/typeck failure or a false pass.

## Test/Build Signals
- Compiletest mode/directives: `check-pass`.
- No inline error annotations are present; success is signaled by clean checking, building, or execution.
