# Research: sources/rust/tests/ui/auto-traits/auto-trait-validation.rs

## Purpose
This diagnostic UI test exercises auto-trait derivation, negative impls, constituent types, and trait-object rules in `sources/rust/tests/ui/auto-traits/auto-trait-validation.rs`. It enables `auto_traits`.

## Important APIs/Data Structures
Named items and implementation surfaces: `foo`, `main`, `Generic`, `Bound`, `LifetimeBound`, `MyTrait`, `AssocTy`, `All`, `All2`, `Bar`.
Attributes and feature gates: `feature`, `allow`.

## Control Flow
Observed control-flow and semantic triggers: `generic/lifetime constraints`.
Inline diagnostics/signals: `^ ERROR auto traits cannot have generic parameters [E0567]`, `^ ERROR auto traits cannot have super traits or lifetime bounds [E0568]`, `^ ERROR auto traits cannot have associated items [E0380]`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `run-rustfix`.

## Integration Points
This file connects to nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 29 source lines; 0 `async` tokens; 0 `.await` tokens; 2 attribute lines; 9 inline diagnostic markers.
