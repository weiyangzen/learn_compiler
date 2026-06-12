# Research: sources/rust/tests/ui/coherence/coherence-overlap-negative-trait.rs

## Purpose
This source is a focused Rust UI regression for trait coherence, overlap, orphan checking, and impl selection diagnostics. It targets coherence overlap negative trait, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `main`. Types/traits: `From`. Impl blocks cover `From<&str> for Box<dyn Error>`, `From<E> for Box<dyn Error> where E: Error`. Compiler-facing constructs include `overlap detection`, `negative impls`, `where-clause overlap`. Enabled unstable features: `with_negative_coherence`.

## Control Flow
The test enters through `main`; then registers trait or inherent impl candidates so coherence can check orphan coverage and overlap; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
Imports: `lib::Error`. External crates: `error_lib`. Auxiliary builds: `error_lib.rs`. Feature gates: `with_negative_coherence`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for trait coherence, overlap, orphan checking, and impl selection diagnostics. Compiletest directives steer the harness with `check-pass`. The auxiliary crate(s) must be built before this test so cross-crate metadata is available. Coherence integration points include orphan checking, overlap search, negative impl handling, and projection normalization.

## Risks
The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Coherence results depend on normalization, orphan coverage, and overlap conservatism; small trait-solver changes may alter accepted impl sets or diagnostics.

## Test/Build Signals
`check-pass` indicates the file should type-check without diagnostics. Auxiliary artifacts `error_lib.rs` must build first.
