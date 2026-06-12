# Research: sources/rust/tests/ui/attributes/attr-order-must-use.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/attr-order-must-use.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `must_use`, `main`.
Attributes and feature gates: `deny`, `must_use`.

## Control Flow
Observed control-flow and semantic triggers: `loops and control-flow exits`.
Inline diagnostics/signals: `^ NOTE lint level is defined here`, `^ NOTE also specified here`, `^ ERROR unused attribute`, `| WARN previously accepted`, `| NOTE `#[deny(unused_attributes)]` implied by `#[deny(unused)]``, `^ ERROR unused return value of `must_use` that must be used`, `| NOTE AAA`, `| NOTE `#[deny(unused_must_use)]` implied by `#[deny(unused)]``.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 19 source lines; 0 `async` tokens; 0 `.await` tokens; 3 attribute lines; 8 inline diagnostic markers.
