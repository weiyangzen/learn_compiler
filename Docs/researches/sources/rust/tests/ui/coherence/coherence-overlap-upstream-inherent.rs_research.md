# Research: sources/rust/tests/ui/coherence/coherence-overlap-upstream-inherent.rs

## Purpose
This source is a focused Rust UI regression for trait coherence, overlap, orphan checking, and impl selection diagnostics. It targets coherence overlap upstream inherent, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `dummy`, `main`. Types/traits: `A`. Impl blocks cover `A<T> where T: Remote`, `A<i16>`. Compiler-facing constructs include `overlap detection`, `inherent impl coherence`, `remote type/trait coverage`, `where-clause overlap`.

## Control Flow
The test enters through `main`; then registers trait or inherent impl candidates so coherence can check orphan coverage and overlap; then expects 1 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
Imports: `coherence_lib::Remote`. External crates: `coherence_lib`. Auxiliary builds: `coherence_lib.rs`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for trait coherence, overlap, orphan checking, and impl selection diagnostics. Compiletest directives steer the harness with `aux-build:coherence_lib.rs`. The auxiliary crate(s) must be built before this test so cross-crate metadata is available. Coherence integration points include orphan checking, overlap search, negative impl handling, and projection normalization.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. Coherence results depend on normalization, orphan coverage, and overlap conservatism; small trait-solver changes may alter accepted impl sets or diagnostics.

## Test/Build Signals
Inline annotations request 1 error(s), 0 warning(s), and 0 note/help marker(s). Auxiliary artifacts `coherence_lib.rs` must build first.
