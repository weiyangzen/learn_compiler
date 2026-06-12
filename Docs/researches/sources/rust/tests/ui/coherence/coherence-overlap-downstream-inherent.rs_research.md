# Research: sources/rust/tests/ui/coherence/coherence-overlap-downstream-inherent.rs

## Purpose
This source is a focused Rust UI regression for trait coherence, overlap, orphan checking, and impl selection diagnostics. It targets coherence overlap downstream inherent, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `dummy`, `f`, `main`. Types/traits: `Sweet`, `Sugar`, `Fruit`, `Bar`, `A`. Impl blocks cover `Sweet<T>`, `A<T, X> where T: Bar<X>`, `A<i32, X>`. Compiler-facing constructs include `overlap detection`, `inherent impl coherence`, `where-clause overlap`.

## Control Flow
The test enters through `main`; then registers trait or inherent impl candidates so coherence can check orphan coverage and overlap; then expects 2 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for trait coherence, overlap, orphan checking, and impl selection diagnostics. Coherence integration points include orphan checking, overlap search, negative impl handling, and projection normalization.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. Coherence results depend on normalization, orphan coverage, and overlap conservatism; small trait-solver changes may alter accepted impl sets or diagnostics.

## Test/Build Signals
Inline annotations request 2 error(s), 0 warning(s), and 0 note/help marker(s).
