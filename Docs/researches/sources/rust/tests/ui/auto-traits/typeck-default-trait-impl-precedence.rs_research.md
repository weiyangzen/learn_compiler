# Research: sources/rust/tests/ui/auto-traits/typeck-default-trait-impl-precedence.rs

## Purpose
This diagnostic UI test exercises auto-trait derivation, negative impls, constituent types, and trait-object rules in `sources/rust/tests/ui/auto-traits/typeck-default-trait-impl-precedence.rs`. It enables `auto_traits, negative_impls`.

## Important APIs/Data Structures
Named items and implementation surfaces: `is_defaulted`, `main`, `Defaulted`, `Signed`, `bound`, `i32`, `u32`, `impl Defaulted for &'a T`, `impl Defaulted for &'a mut T`, `impl Signed for i32`.
Attributes and feature gates: `feature`.

## Control Flow
Observed control-flow and semantic triggers: `trait implementations`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ ERROR the trait bound `&'static u32: Defaulted` is not satisfied`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 21 source lines; 0 `async` tokens; 0 `.await` tokens; 2 attribute lines; 1 inline diagnostic markers.
