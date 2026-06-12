# Research: sources/rust/tests/ui/attributes/may_dangle.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/may_dangle.rs`. It enables `dropck_eyepatch`.

## Important APIs/Data Structures
Named items and implementation surfaces: `drop`, `main`, `Implee1`, `Implee2`, `Implee3`, `Implee`, `Dangling`, `NotDrop`, `Drop`, `generic`, `param`, `N`; plus 9 more.
Attributes and feature gates: `feature`, `may_dangle`.

## Control Flow
Observed control-flow and semantic triggers: `trait implementations`, `generic/lifetime constraints`, `unsafe operations or unsafe attributes`, `loops and control-flow exits`, `compile-time constants or const generics`.
Inline diagnostics/signals: `^ ERROR must be applied to a lifetime or type generic parameter in `Drop` impl`, `ERROR must be applied to a lifetime or type generic parameter in `Drop` impl`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery; unsafe checking and edition-sensitive unsafe-attribute rules are relevant.

## Test/Build Signals
Signals visible from the source: 53 source lines; 0 `async` tokens; 0 `.await` tokens; 5 attribute lines; 8 inline diagnostic markers.
