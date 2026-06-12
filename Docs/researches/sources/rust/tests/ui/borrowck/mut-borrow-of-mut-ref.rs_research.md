# Research: sources/rust/tests/ui/borrowck/mut-borrow-of-mut-ref.rs

## Purpose
`sources/rust/tests/ui/borrowck/mut-borrow-of-mut-ref.rs` is a compile-fail UI test with inline expected diagnostics for mutable and shared borrow conflict detection. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior. The source comment states: "Suggest not mutably borrowing a mutable reference"

## Important APIs/Data Structures
- Local functions and entry points: `f`, `g`, `h`, `bar`, `baz`.
- Local data structures and aliases: `Foo`.
- Inline diagnostic annotations (`//~`) are part of the test contract and bind errors, warnings, helps, or notes to nearby spans.

## Control Flow
The test is organized as item-level functions (`f`, `g`, `h`, `bar`, `baz`) that the UI harness type-checks even when no runtime entry point is needed. Borrowck-sensitive operations are arranged so the MIR borrow checker must reason about the lifetime of loans, moves, reborrows, drop scopes, or initialization state at each statement boundary. Expected diagnostics include 9 distinct annotated message pattern(s), so diagnostic wording and span placement are part of the observable flow.

## Dependencies
no external crate imports; the test is mostly self-contained Rust code; crate attributes: `#![crate_type = "rlib"]`.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file integrates with MIR borrow checking, region inference, move-path analysis, definite-initialization tracking, and diagnostic suggestion code. Directives present here: `run-rustfix`.

## Risks
- Inline diagnostics can become stale when compiler wording, primary spans, or suggestion labels change even if the semantic behavior is still correct.
- Small edits can change MIR drop scopes or non-lexical lifetime regions, accidentally turning the test from a borrowck regression into a parser/typeck failure or a false pass.

## Test/Build Signals
- Compiletest mode/directives: `run-rustfix`.
- Expected diagnostic patterns: `: cannot borrow`, `: not mutable`, `: the binding is already a mutable borrow`, `: consider making the binding mutable if you need to reborrow multiple times`, `: cannot borrow as mutable`.
