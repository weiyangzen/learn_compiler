# Research: sources/rust/tests/ui/coherence/coherence-cow.rs

## Purpose
This source is a focused Rust UI regression for trait coherence, overlap, orphan checking, and impl selection diagnostics. It targets coherence cow, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `main`. Types/traits: `Cover`. Impl blocks cover `Remote for Pair<T,Cover<T>>`, `Remote for Pair<Cover<T>,T>`, `Remote for Pair<Cover<T>,U>`. Compiler-facing constructs include `remote type/trait coverage`.

## Control Flow
The test enters through `main`; then registers trait or inherent impl candidates so coherence can check orphan coverage and overlap; then relies on the UI harness to compare the observed compiler output with checked-in expectations.

## Dependencies
Imports: `lib::{Remote,Pair}`. External crates: `coherence_lib`. Auxiliary builds: `coherence_lib.rs`. Conditional compilation: `any(re_a)`, `any(re_b)`, `any(re_c)`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for trait coherence, overlap, orphan checking, and impl selection diagnostics. Compiletest directives steer the harness with `revisions: re_a re_b re_c`. The auxiliary crate(s) must be built before this test so cross-crate metadata is available. Coherence integration points include orphan checking, overlap search, negative impl handling, and projection normalization.

## Risks
Coherence results depend on normalization, orphan coverage, and overlap conservatism; small trait-solver changes may alter accepted impl sets or diagnostics.

## Test/Build Signals
Auxiliary artifacts `coherence_lib.rs` must build first.
