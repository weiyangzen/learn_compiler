# Research: sources/rust/tests/ui/coherence/auxiliary/go_trait.rs

## Purpose
This source is a focused Rust UI regression for trait coherence, overlap, orphan checking, and impl selection diagnostics. It targets go trait, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `go`, `go_mut`, `go_once`. Types/traits: `Go`, `GoMut`, `GoOnce`. Compiler-facing constructs include `where-clause overlap`. Enabled unstable features: `specialization`.

## Control Flow
The test enters through `go`; then registers trait or inherent impl candidates so coherence can check orphan coverage and overlap; then relies on the UI harness to compare the observed compiler output with checked-in expectations.

## Dependencies
Feature gates: `specialization`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for trait coherence, overlap, orphan checking, and impl selection diagnostics. Coherence integration points include orphan checking, overlap search, negative impl handling, and projection normalization.

## Risks
The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Coherence results depend on normalization, orphan coverage, and overlap conservatism; small trait-solver changes may alter accepted impl sets or diagnostics.

## Test/Build Signals
The expected signal is stable compiletest output for this UI fixture, including success or diagnostics captured by the harness.
