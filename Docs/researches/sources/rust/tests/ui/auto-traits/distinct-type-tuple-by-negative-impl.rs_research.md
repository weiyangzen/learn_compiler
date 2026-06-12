# Research: sources/rust/tests/ui/auto-traits/distinct-type-tuple-by-negative-impl.rs

## Purpose
This check-pass UI test exercises auto-trait derivation, negative impls, constituent types, and trait-object rules in `sources/rust/tests/ui/auto-traits/distinct-type-tuple-by-negative-impl.rs`. It enables `auto_traits, negative_impls`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`, `NotSame`, `OneOfEach`, `impl !NotSame for (A, A)`, `impl OneOfEach for (A,)`.
Attributes and feature gates: `feature`.

## Control Flow
Observed control-flow and semantic triggers: `trait implementations`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `check-pass`.

## Integration Points
This file connects to nightly feature gating.

## Risks
Key maintenance risks: attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 21 source lines; 0 `async` tokens; 0 `.await` tokens; 2 attribute lines; 0 inline diagnostic markers.
