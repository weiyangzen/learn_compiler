# Research: sources/rust/tests/ui/auto-traits/auto-traits.rs

## Purpose
This run-pass UI test exercises auto-trait derivation, negative impls, constituent types, and trait-object rules in `sources/rust/tests/ui/auto-traits/auto-traits.rs`. It enables `auto_traits, negative_impls`.

## Important APIs/Data Structures
Named items and implementation surfaces: `take_auto`, `take_auto_unsafe`, `main`, `AutoBool`, `Auto`, `AutoUnsafe`, `AutoInner`, `AutoUnsafeInner`, `object`, `impl !Auto for bool`, `impl !AutoUnsafe for bool`, `impl Auto for AutoBool`; plus 1 more.
Attributes and feature gates: `allow`, `feature`.

## Control Flow
Observed control-flow and semantic triggers: `trait implementations`, `generic/lifetime constraints`, `unsafe operations or unsafe attributes`, `loops and control-flow exits`.
Inline diagnostics/signals: `WARN trait `AutoInner` is never used`, `WARN trait `AutoUnsafeInner` is never used`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `run-pass`.

## Integration Points
This file connects to nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery; unsafe checking and edition-sensitive unsafe-attribute rules are relevant.

## Test/Build Signals
Signals visible from the source: 32 source lines; 0 `async` tokens; 0 `.await` tokens; 3 attribute lines; 2 inline diagnostic markers.
