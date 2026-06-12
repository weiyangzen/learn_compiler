# Research: sources/rust/tests/ui/coherence/coherence-blanket-conflicts-with-specific-multidispatch.rs

## Purpose
This source is a focused Rust UI regression for trait coherence, overlap, orphan checking, and impl selection diagnostics. It targets coherence blanket conflicts with specific multidispatch, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `get`, `main`. Types/traits: `MyTrait`, `MyType`. Impl blocks cover `MyTrait<T> for T`, `MyTrait<MyType> for MyType`. Compiler-facing constructs include `blanket impl conflicts`.

## Control Flow
The test enters through `main`; then registers trait or inherent impl candidates so coherence can check orphan coverage and overlap; then expects 2 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
Imports: `std::fmt::Debug`, `std::default::Default`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for trait coherence, overlap, orphan checking, and impl selection diagnostics. Coherence integration points include orphan checking, overlap search, negative impl handling, and projection normalization.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. Coherence results depend on normalization, orphan coverage, and overlap conservatism; small trait-solver changes may alter accepted impl sets or diagnostics.

## Test/Build Signals
Inline annotations request 2 error(s), 0 warning(s), and 0 note/help marker(s).
