# Research: sources/rust/tests/ui/borrowck/two-phase-nonrecv-autoref.rs

## Purpose
`sources/rust/tests/ui/borrowck/two-phase-nonrecv-autoref.rs` is a compile-fail UI test with inline expected diagnostics for two-phase mutable borrow reservation and activation behavior. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior. The source comment states: "the above revision is disabled until two-phase-beyond-autoref support is better"

## Important APIs/Data Structures
- Local functions and entry points: `foo`, `deref_coercion`, `overloaded_call_traits`, `twice_ten_om`, `twice_ten_oi`, `twice_ten_oo`, `m`, `i`, `double_access`, `coerce_unsized`, `index`, `index_mut`, plus 2 more.
- Local data structures and aliases: `T`, `S`, `I`, `TwoMethods`, `Output`.
- Local/test macros invoked: `vec`.
- Inline diagnostic annotations (`//~`) are part of the test contract and bind errors, warnings, helps, or notes to nearby spans.

## Control Flow
`main` is the top-level driver; it constructs the local values, invokes helper functions, and either reaches the assertions for run-pass coverage or intentionally reaches annotated compile-time failures. Borrowck-sensitive operations are arranged so the MIR borrow checker must reason about the lifetime of loans, moves, reborrows, drop scopes, or initialization state at each statement boundary. Expected diagnostics include 4 distinct annotated message pattern(s), so diagnostic wording and span placement are part of the observable flow.

## Dependencies
imported crates/modules: `std::ops::{Index, IndexMut}`.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file integrates with MIR borrow checking, region inference, move-path analysis, definite-initialization tracking, and diagnostic suggestion code. Directives present here: `revisions: base`, `unused-revision-names: g2p`, `[g2p]compile-flags: -Z two-phase-beyond-autoref`. Revision-specific expectations are encoded for `base`.

## Risks
- Inline diagnostics can become stale when compiler wording, primary spans, or suggestion labels change even if the semantic behavior is still correct.
- Small edits can change MIR drop scopes or non-lexical lifetime regions, accidentally turning the test from a borrowck regression into a parser/typeck failure or a false pass.

## Test/Build Signals
- Compiletest infers the expected outcome from inline annotations and default UI-test behavior.
- Expected diagnostic patterns: `cannot borrow `*f` as mutable more than once at a time`, `use of moved value: `f`, `cannot borrow `a` as immutable because it is also borrowed as mutable [E0502]`, `cannot borrow `i` as immutable because it is also borrowed as mutable [E0502]`.
- Revisions: `base`.
