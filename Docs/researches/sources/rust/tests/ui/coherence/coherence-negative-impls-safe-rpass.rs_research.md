# Research: sources/rust/tests/ui/coherence/coherence-negative-impls-safe-rpass.rs

## Purpose
This source is a focused Rust UI regression for trait coherence, overlap, orphan checking, and impl selection diagnostics. It targets coherence negative impls safe rpass, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `main`. Types/traits: `TestType`. Impl blocks cover `!Send for TestType`. Compiler-facing constructs include `negative impls`, `Send impl coherence`. Enabled unstable features: `negative_impls`.

## Control Flow
The test enters through `main`; then registers trait or inherent impl candidates so coherence can check orphan coverage and overlap; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
Feature gates: `negative_impls`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for trait coherence, overlap, orphan checking, and impl selection diagnostics. Compiletest directives steer the harness with `run-pass`. Coherence integration points include orphan checking, overlap search, negative impl handling, and projection normalization.

## Risks
The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Coherence results depend on normalization, orphan coverage, and overlap conservatism; small trait-solver changes may alter accepted impl sets or diagnostics.

## Test/Build Signals
The strongest signal is `run-pass`: the program must compile and execute successfully under compiletest.
