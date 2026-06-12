# Research: sources/rust/tests/ui/coherence/coherence-fn-covariant-bound-vs-static.rs

## Purpose
This source is a focused Rust UI regression for trait coherence, overlap, orphan checking, and impl selection diagnostics. It targets coherence fn covariant bound vs static, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `main`. Types/traits: `Trait`. Impl blocks cover `Trait for for<'r> fn(fn(&'r ()))`, `Trait for fn(fn(&'a ()))`. Compiler-facing constructs include `subtyping or lifetime overlap`, `where-clause overlap`.

## Control Flow
The test enters through `main`; then registers trait or inherent impl candidates so coherence can check orphan coverage and overlap; then expects 0 error annotation(s) and 2 warning annotation(s) to match rustc output.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for trait coherence, overlap, orphan checking, and impl selection diagnostics. Compiletest directives steer the harness with `check-pass`. Coherence integration points include orphan checking, overlap search, negative impl handling, and projection normalization.

## Risks
Coherence results depend on normalization, orphan coverage, and overlap conservatism; small trait-solver changes may alter accepted impl sets or diagnostics.

## Test/Build Signals
`check-pass` indicates the file should type-check without diagnostics. Inline annotations request 0 error(s), 2 warning(s), and 0 note/help marker(s).
