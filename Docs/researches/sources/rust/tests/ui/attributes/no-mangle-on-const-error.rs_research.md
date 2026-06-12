# Research: sources/rust/tests/ui/attributes/no-mangle-on-const-error.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/no-mangle-on-const-error.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`, `RAH`, `items`.
Attributes and feature gates: `deny`, `no_mangle`.

## Control Flow
Observed control-flow and semantic triggers: `loops and control-flow exits`, `compile-time constants or const generics`.
Inline diagnostics/signals: `^ ERROR const items should never be `#[no_mangle]``.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `run-rustfix`.

## Integration Points
This file connects to stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 10 source lines; 0 `async` tokens; 0 `.await` tokens; 2 attribute lines; 1 inline diagnostic markers.
