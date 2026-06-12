# Research: sources/rust/tests/ui/coherence/coherence-impl-trait-for-marker-trait-positive.rs

## Purpose
This source is a focused Rust UI regression for trait coherence, overlap, orphan checking, and impl selection diagnostics. It targets coherence impl trait for marker trait positive, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `main`. Types/traits: `Marker1`, `Marker2`, `Object`, `Marker3`, `Marker4`. Impl blocks cover `Marker1 for dyn Object + Marker2`, `Marker2 for dyn Object + Marker2`, `Send for dyn Marker2`, `Marker2 for dyn Object`, `Send for dyn Object`, `Send for dyn Object + Marker2`, `Marker3 for T`, `Marker4 for T`. Compiler-facing constructs include `orphan rules`, `negative impls`, `blanket impl conflicts`, `Send impl coherence`, `Sized impl coherence`. Enabled unstable features: `auto_traits`, `negative_impls`.

## Control Flow
The test enters through `main`; then registers trait or inherent impl candidates so coherence can check orphan coverage and overlap; then expects 9 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
Feature gates: `auto_traits`, `negative_impls`. Unsafe-sensitive code appears 3 time(s).

## Integration Points
This file integrates with Rust compiletest as a UI fixture for trait coherence, overlap, orphan checking, and impl selection diagnostics. Coherence integration points include orphan checking, overlap search, negative impl handling, and projection normalization.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Coherence results depend on normalization, orphan coverage, and overlap conservatism; small trait-solver changes may alter accepted impl sets or diagnostics.

## Test/Build Signals
Inline annotations request 9 error(s), 0 warning(s), and 0 note/help marker(s).
