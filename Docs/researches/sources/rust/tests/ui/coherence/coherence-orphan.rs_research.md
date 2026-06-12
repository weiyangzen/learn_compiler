# Research: sources/rust/tests/ui/coherence/coherence-orphan.rs

## Purpose
This source is a focused Rust UI regression for trait coherence, overlap, orphan checking, and impl selection diagnostics. It targets coherence orphan, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `main`. Types/traits: `TheType`. Impl blocks cover `TheTrait<usize> for isize`, `TheTrait<TheType> for isize`, `TheTrait<isize> for TheType`, `!Send for Vec<isize>`. Compiler-facing constructs include `orphan rules`, `negative impls`, `Send impl coherence`. Enabled unstable features: `negative_impls`.

## Control Flow
The test enters through `main`; then registers trait or inherent impl candidates so coherence can check orphan coverage and overlap; then expects 2 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
Imports: `lib::TheTrait`. External crates: `coherence_orphan_lib`. Auxiliary builds: `coherence_orphan_lib.rs`. Feature gates: `negative_impls`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for trait coherence, overlap, orphan checking, and impl selection diagnostics. Compiletest directives steer the harness with `aux-build:coherence_orphan_lib.rs`. The auxiliary crate(s) must be built before this test so cross-crate metadata is available. Coherence integration points include orphan checking, overlap search, negative impl handling, and projection normalization.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Coherence results depend on normalization, orphan coverage, and overlap conservatism; small trait-solver changes may alter accepted impl sets or diagnostics.

## Test/Build Signals
Inline annotations request 2 error(s), 0 warning(s), and 0 note/help marker(s). Auxiliary artifacts `coherence_orphan_lib.rs` must build first.
