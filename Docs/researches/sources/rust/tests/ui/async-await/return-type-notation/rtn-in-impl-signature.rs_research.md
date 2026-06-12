# Research: sources/rust/tests/ui/async-await/return-type-notation/rtn-in-impl-signature.rs

## Purpose
This diagnostic UI test exercises return type notation around async trait methods and future bounds in `sources/rust/tests/ui/async-await/return-type-notation/rtn-in-impl-signature.rs`. It enables `return_type_notation`.

## Important APIs/Data Structures
Named items and implementation surfaces: `bar`, `main`, `Super1`, `items`, `impl Super1<'_, bar(..): Send> for ()`.
Attributes and feature gates: `feature`.

## Control Flow
Observed control-flow and semantic triggers: `trait implementations`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ ERROR associated item constraints are not allowed here`, `| ERROR not all trait items implemented`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 13 source lines; 0 `async` tokens; 0 `.await` tokens; 1 attribute lines; 2 inline diagnostic markers.
