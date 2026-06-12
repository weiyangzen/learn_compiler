# Research: sources/rust/tests/ui/coherence/coherence-default-trait-impl.rs

## Purpose
This source is a focused Rust UI regression for trait coherence, overlap, orphan checking, and impl selection diagnostics. It targets coherence default trait impl, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `main`. Types/traits: `MySafeTrait`, `Foo`, `MyUnsafeTrait`. Impl blocks cover `MySafeTrait for Foo`, `MyUnsafeTrait for Foo`. Compiler-facing constructs include `negative impls`. Enabled unstable features: `auto_traits`, `negative_impls`.

## Control Flow
The test enters through `main`; then registers trait or inherent impl candidates so coherence can check orphan coverage and overlap; then expects 2 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
Feature gates: `auto_traits`, `negative_impls`. Unsafe-sensitive code appears 2 time(s).

## Integration Points
This file integrates with Rust compiletest as a UI fixture for trait coherence, overlap, orphan checking, and impl selection diagnostics. Coherence integration points include orphan checking, overlap search, negative impl handling, and projection normalization.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Coherence results depend on normalization, orphan coverage, and overlap conservatism; small trait-solver changes may alter accepted impl sets or diagnostics.

## Test/Build Signals
Inline annotations request 2 error(s), 0 warning(s), and 0 note/help marker(s).
