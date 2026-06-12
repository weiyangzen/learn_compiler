# Research: sources/rust/tests/ui/coherence/coherence-negative-impls-copy.rs

## Purpose
This source is a focused Rust UI regression for trait coherence, overlap, orphan checking, and impl selection diagnostics. It targets coherence negative impls copy, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `drop`. Types/traits: `NonCopy`, `NeverCopy`, `WithDrop`, `Type`, `Trait`, `ExternType`. Impl blocks cover `!Copy for NeverCopy`, `Drop for WithDrop`, `!Copy for WithDrop`, `!Copy for &mut Type`, `!Copy for dyn Trait`, `!Copy for ExternType`. Compiler-facing constructs include `negative impls`, `Copy impl coherence`. Extern ABIs present: `C`. Enabled unstable features: `negative_impls`, `extern_types`.

## Control Flow
The test enters through `drop`; then registers trait or inherent impl candidates so coherence can check orphan coverage and overlap; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
Feature gates: `negative_impls`, `extern_types`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for trait coherence, overlap, orphan checking, and impl selection diagnostics. Compiletest directives steer the harness with `check-pass`. Coherence integration points include orphan checking, overlap search, negative impl handling, and projection normalization.

## Risks
The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Coherence results depend on normalization, orphan coverage, and overlap conservatism; small trait-solver changes may alter accepted impl sets or diagnostics.

## Test/Build Signals
`check-pass` indicates the file should type-check without diagnostics.
