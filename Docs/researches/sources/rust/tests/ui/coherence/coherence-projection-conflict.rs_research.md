# Research: sources/rust/tests/ui/coherence/coherence-projection-conflict.rs

## Purpose
This source is a focused Rust UI regression for trait coherence, overlap, orphan checking, and impl selection diagnostics. It targets coherence projection conflict, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `foo`, `main`. Types/traits: `Foo`, `Bar`, `Output`. Impl blocks cover `Foo<i32> for i32`, `Foo<A::Output> for A`, `Bar for i32`. Compiler-facing constructs include `associated type projection coherence`.

## Control Flow
The test enters through `main`; then registers trait or inherent impl candidates so coherence can check orphan coverage and overlap; then expects 1 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
Imports: `std::marker::PhantomData`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for trait coherence, overlap, orphan checking, and impl selection diagnostics. Coherence integration points include orphan checking, overlap search, negative impl handling, and projection normalization.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. Coherence results depend on normalization, orphan coverage, and overlap conservatism; small trait-solver changes may alter accepted impl sets or diagnostics.

## Test/Build Signals
Inline annotations request 1 error(s), 0 warning(s), and 0 note/help marker(s).
