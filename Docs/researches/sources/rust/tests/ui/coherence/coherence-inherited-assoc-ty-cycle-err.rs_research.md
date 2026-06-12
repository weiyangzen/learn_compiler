# Research: sources/rust/tests/ui/coherence/coherence-inherited-assoc-ty-cycle-err.rs

## Purpose
This source is a focused Rust UI regression for trait coherence, overlap, orphan checking, and impl selection diagnostics. It targets coherence inherited assoc ty cycle err, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `main`. Types/traits: `Trait`, `Assoc`. Impl blocks cover `Trait<T> for Vec<T>`, `Trait<u8> for Vec<u8>`, `Trait<T> for String`, `Trait<<Vec<u8> as Trait<u8>>::Assoc> for String`. Compiler-facing constructs include ordinary Rust expressions plus compiletest annotations. Enabled unstable features: `specialization`.

## Control Flow
The test enters through `main`; then registers trait or inherent impl candidates so coherence can check orphan coverage and overlap; then expects 1 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
Feature gates: `specialization`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for trait coherence, overlap, orphan checking, and impl selection diagnostics. Coherence integration points include orphan checking, overlap search, negative impl handling, and projection normalization.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Coherence results depend on normalization, orphan coverage, and overlap conservatism; small trait-solver changes may alter accepted impl sets or diagnostics.

## Test/Build Signals
Inline annotations request 1 error(s), 0 warning(s), and 0 note/help marker(s).
