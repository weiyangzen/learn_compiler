# Research: sources/rust/tests/ui/auto-traits/bad-generics-on-dyn.rs

## Purpose
This diagnostic UI test exercises auto-trait derivation, negative impls, constituent types, and trait-object rules in `sources/rust/tests/ui/auto-traits/bad-generics-on-dyn.rs`. It enables `auto_traits`.

## Important APIs/Data Structures
Named items and implementation surfaces: `f`, `main`, `Trait1`.
Attributes and feature gates: `feature`.

## Control Flow
Observed control-flow and semantic triggers: `generic/lifetime constraints`.
Inline diagnostics/signals: `^ ERROR auto traits cannot have generic parameters`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 11 source lines; 0 `async` tokens; 0 `.await` tokens; 1 attribute lines; 1 inline diagnostic markers.
