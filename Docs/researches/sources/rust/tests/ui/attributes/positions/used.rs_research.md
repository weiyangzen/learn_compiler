# Research: sources/rust/tests/ui/attributes/positions/used.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/positions/used.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `foo`, `Foo`, `Bar`, `FOO`, `BAR`, `impl Bar for Foo`.
Attributes and feature gates: `crate_type`, `used`.

## Control Flow
Observed control-flow and semantic triggers: `trait implementations`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: `ERROR attribute cannot be used on`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 23 source lines; 0 `async` tokens; 0 `.await` tokens; 7 attribute lines; 5 inline diagnostic markers.
