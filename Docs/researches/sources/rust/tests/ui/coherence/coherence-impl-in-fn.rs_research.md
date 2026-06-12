# Research: sources/rust/tests/ui/coherence/coherence-impl-in-fn.rs

## Purpose
This source is a focused Rust UI regression for trait coherence, overlap, orphan checking, and impl selection diagnostics. It targets coherence impl in fn, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `main`, `eq`, `ne`. Types/traits: `x`. Impl blocks cover `::std::cmp::PartialEq for x`. Compiler-facing constructs include `Copy impl coherence`.

## Control Flow
The test enters through `main`; then registers trait or inherent impl candidates so coherence can check orphan coverage and overlap; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for trait coherence, overlap, orphan checking, and impl selection diagnostics. Compiletest directives steer the harness with `run-pass`. Coherence integration points include orphan checking, overlap search, negative impl handling, and projection normalization.

## Risks
Coherence results depend on normalization, orphan coverage, and overlap conservatism; small trait-solver changes may alter accepted impl sets or diagnostics.

## Test/Build Signals
The strongest signal is `run-pass`: the program must compile and execute successfully under compiletest.
