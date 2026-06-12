# Research: sources/rust/tests/ui/auto-traits/typeck-auto-trait-no-supertraits-2.rs

## Purpose
This diagnostic UI test exercises auto-trait derivation, negative impls, constituent types, and trait-object rules in `sources/rust/tests/ui/auto-traits/typeck-auto-trait-no-supertraits-2.rs`. It enables `auto_traits, negative_impls`.

## Important APIs/Data Structures
Named items and implementation surfaces: `copy`, `main`, `NoClone`, `Magic`, `impl Magic for T`.
Attributes and feature gates: `feature`, `derive`.

## Control Flow
Observed control-flow and semantic triggers: `trait implementations`, `macros or macro expansion`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: `ERROR E0568`, `^ ERROR E0568`, `^ ERROR: use of moved value`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 17 source lines; 0 `async` tokens; 0 `.await` tokens; 3 attribute lines; 3 inline diagnostic markers.
