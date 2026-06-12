# Research: sources/rust/tests/ui/auto-traits/auto-trait-phantom-data-bounds.rs

## Purpose
This diagnostic UI test exercises auto-trait derivation, negative impls, constituent types, and trait-object rules in `sources/rust/tests/ui/auto-traits/auto-trait-phantom-data-bounds.rs`. It enables `auto_traits`.

## Important APIs/Data Structures
Named items and implementation surfaces: `is_zen`, `not_sync`, `nested_not_sync`, `main`, `Guard`, `Nested`, `checks`, `Zen`, `itself`, `impl Zen for &'a T where T: Sync`.
Attributes and feature gates: `feature`.

## Control Flow
Observed control-flow and semantic triggers: `trait implementations`, `generic/lifetime constraints`, `unsafe operations or unsafe attributes`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ ERROR `T` cannot be shared between threads safely [E0277]`.

## Dependencies
Imports and external crates: `std::marker::PhantomData`.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery; unsafe checking and edition-sensitive unsafe-attribute rules are relevant.

## Test/Build Signals
Signals visible from the source: 30 source lines; 0 `async` tokens; 0 `.await` tokens; 1 attribute lines; 2 inline diagnostic markers.
