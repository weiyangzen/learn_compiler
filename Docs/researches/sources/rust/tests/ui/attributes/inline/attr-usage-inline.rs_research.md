# Research: sources/rust/tests/ui/attributes/inline/attr-usage-inline.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/inline/attr-usage-inline.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `f`, `main`, `S`, `I`, `m_e`, `m`.
Attributes and feature gates: `inline`, `macro_export`.

## Control Flow
Observed control-flow and semantic triggers: `macros or macro expansion`.
Inline diagnostics/signals: `ERROR: attribute cannot be used on`, `^ WARN attribute cannot be used on`, `| WARN previously accepted`, `ERROR: attribute should be applied to function or closure`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 32 source lines; 0 `async` tokens; 0 `.await` tokens; 6 attribute lines; 8 inline diagnostic markers.
