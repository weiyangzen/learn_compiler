# Research: sources/rust/tests/ui/attributes/lint_on_root.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/lint_on_root.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`.
Attributes and feature gates: `inline`.

## Control Flow
Observed control-flow and semantic triggers: `macros or macro expansion`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ ERROR: valid forms for the attribute are `#![inline(always)]`, `#![inline(never)]`, and `#![inline]` [ill_formed_attribute_input]`, `| WARN this was previously accepted by the compiler but is being phased out; it will become a hard error in a future release!`, `| ERROR attribute cannot be used on`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 8 source lines; 0 `async` tokens; 0 `.await` tokens; 1 attribute lines; 3 inline diagnostic markers.
