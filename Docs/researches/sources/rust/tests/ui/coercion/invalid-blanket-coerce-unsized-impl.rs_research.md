# Research: sources/rust/tests/ui/coercion/invalid-blanket-coerce-unsized-impl.rs

## Purpose
This source is a focused Rust UI regression for type coercion, unsizing, reborrow, and least-upper-bound behavior. It targets invalid blanket coerce unsized impl, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `main`. Constants/statics: `C`. Impl blocks cover `std::ops::CoerceUnsized<A> for A`. Compiler-facing constructs include `unsizing coercions`, `function item or pointer coercions`. Enabled unstable features: `coerce_unsized`.

## Control Flow
The test enters through `main`; then lets expression typing attempt coercions at argument, return, assignment, array, or LUB sites; then expects 2 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
Feature gates: `coerce_unsized`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for type coercion, unsizing, reborrow, and least-upper-bound behavior. Coercion integration points include expected-type propagation, autoderef/autoref, unsizing, trait object normalization, and LUB computation.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Coercion behavior is affected by expected-type propagation order and may change when inference fallback or trait object rules change.

## Test/Build Signals
Inline annotations request 2 error(s), 0 warning(s), and 0 note/help marker(s).
