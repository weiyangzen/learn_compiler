# Research: sources/rust/tests/ui/coherence/coherence-impls-sized.rs

## Purpose
This source is a focused Rust UI regression for trait coherence, overlap, orphan checking, and impl selection diagnostics. It targets coherence impls sized, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `main`. Types/traits: `TestE`, `MyType`, `NotSync`. Constants/statics: `NotSync`. Impl blocks cover `!Sync for NotSync`, `Sized for TestE`, `Sized for MyType`, `Sized for (MyType, MyType)`, `Sized for &'static NotSync`, `Sized for [MyType]`, `Sized for &'static [NotSync]`. Compiler-facing constructs include `negative impls`, `Copy impl coherence`, `Sized impl coherence`. Enabled unstable features: `negative_impls`.

## Control Flow
The test enters through `main`; then registers trait or inherent impl candidates so coherence can check orphan coverage and overlap; then expects 9 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
Imports: `std::marker::Copy`. Feature gates: `negative_impls`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for trait coherence, overlap, orphan checking, and impl selection diagnostics. Coherence integration points include orphan checking, overlap search, negative impl handling, and projection normalization.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Coherence results depend on normalization, orphan coverage, and overlap conservatism; small trait-solver changes may alter accepted impl sets or diagnostics.

## Test/Build Signals
Inline annotations request 9 error(s), 0 warning(s), and 0 note/help marker(s).
