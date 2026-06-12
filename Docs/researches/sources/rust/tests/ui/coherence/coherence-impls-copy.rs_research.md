# Research: sources/rust/tests/ui/coherence/coherence-impls-copy.rs

## Purpose
This source is a focused Rust UI regression for trait coherence, overlap, orphan checking, and impl selection diagnostics. It targets coherence impls copy, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `clone`, `main`. Types/traits: `TestE`, `MyType`, `NotSync`. Constants/statics: `mut`, `NotSync`. Impl blocks cover `Copy for i32`, `!Sync for NotSync`, `Copy for TestE`, `Clone for TestE`, `Copy for MyType`, `Copy for &'static mut MyType`, `Clone for MyType`, `Copy for (MyType, MyType)`, plus 3 more. Compiler-facing constructs include `negative impls`, `Copy impl coherence`. Enabled unstable features: `negative_impls`.

## Control Flow
The test enters through `main`; then registers trait or inherent impl candidates so coherence can check orphan coverage and overlap; then expects 8 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
Imports: `std::marker::Copy`. Feature gates: `negative_impls`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for trait coherence, overlap, orphan checking, and impl selection diagnostics. Coherence integration points include orphan checking, overlap search, negative impl handling, and projection normalization.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Coherence results depend on normalization, orphan coverage, and overlap conservatism; small trait-solver changes may alter accepted impl sets or diagnostics.

## Test/Build Signals
Inline annotations request 8 error(s), 0 warning(s), and 0 note/help marker(s).
