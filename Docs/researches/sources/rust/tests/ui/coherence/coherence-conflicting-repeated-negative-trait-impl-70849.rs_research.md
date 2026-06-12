# Research: sources/rust/tests/ui/coherence/coherence-conflicting-repeated-negative-trait-impl-70849.rs

## Purpose
This source is a focused Rust UI regression for trait coherence, overlap, orphan checking, and impl selection diagnostics. It targets coherence conflicting repeated negative trait impl regression for issue 70849, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `main`. Types/traits: `MyType`. Impl blocks cover `!Clone for &mut MyType`. Compiler-facing constructs include `negative impls`. Enabled unstable features: `negative_impls`.

## Control Flow
The test enters through `main`; then registers trait or inherent impl candidates so coherence can check orphan coverage and overlap; then expects 1 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
Feature gates: `negative_impls`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for trait coherence, overlap, orphan checking, and impl selection diagnostics. Compiletest directives steer the harness with `edition: 2021`. Coherence integration points include orphan checking, overlap search, negative impl handling, and projection normalization.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Coherence results depend on normalization, orphan coverage, and overlap conservatism; small trait-solver changes may alter accepted impl sets or diagnostics.

## Test/Build Signals
Inline annotations request 1 error(s), 0 warning(s), and 0 note/help marker(s).
