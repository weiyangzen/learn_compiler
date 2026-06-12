# Research: sources/rust/tests/ui/attributes/unknown-attr.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/unknown-attr.rs`. It enables `custom_inner_attributes`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`.
Attributes and feature gates: `feature`, `mutable_doc`, `dance`.

## Control Flow
Observed control-flow and semantic triggers: The control path is minimal and exists mainly to trigger parsing or type-checking.
Inline diagnostics/signals: `^ ERROR cannot find attribute `mutable_doc` in this scope`, `^ ERROR cannot find attribute `dance` in this scope`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 12 source lines; 0 `async` tokens; 0 `.await` tokens; 4 attribute lines; 3 inline diagnostic markers.
