# Research: sources/rust/tests/ui/coherence/coherence-negative-outlives-lifetimes.rs

## Purpose
This source is a focused Rust UI regression for trait coherence, overlap, orphan checking, and impl selection diagnostics. It targets coherence negative outlives lifetimes, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `main`. Types/traits: `MyPredicate`, `MyTrait`. Impl blocks cover `!MyPredicate<'a> for &'a T where T: 'a`, `MyTrait<'a> for &'a T`. Compiler-facing constructs include `negative impls`, `where-clause overlap`. Enabled unstable features: `negative_impls`.

## Control Flow
The test enters through `main`; then registers trait or inherent impl candidates so coherence can check orphan coverage and overlap; then relies on the UI harness to compare the observed compiler output with checked-in expectations.

## Dependencies
Feature gates: `negative_impls`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for trait coherence, overlap, orphan checking, and impl selection diagnostics. Compiletest directives steer the harness with `revisions: stock with_negative_coherence`, `[with_negative_coherence] known-bug: unknown`. Coherence integration points include orphan checking, overlap search, negative impl handling, and projection normalization.

## Risks
The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Coherence results depend on normalization, orphan coverage, and overlap conservatism; small trait-solver changes may alter accepted impl sets or diagnostics.

## Test/Build Signals
The expected signal is stable compiletest output for this UI fixture, including success or diagnostics captured by the harness.
