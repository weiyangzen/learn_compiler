# Research: sources/rust/tests/ui/coherence/coherence-rfc447-constrained.rs

## Purpose
This source is a focused Rust UI regression for trait coherence, overlap, orphan checking, and impl selection diagnostics. It targets coherence rfc447 constrained, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `name`, `main`. Types/traits: `IsU32`, `Mirror`, `Bar`, `Foo`, `Image`. Constants/statics: `str`. Impl blocks cover `IsU32 for u32`, `Mirror for T`, `Foo for u64`, `Foo for T`. Compiler-facing constructs include `associated type projection coherence`, `Sized impl coherence`, `where-clause overlap`.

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
