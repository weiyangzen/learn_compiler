# Research: sources/rust/tests/ui/attributes/align-on-fields-143987.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/align-on-fields-143987.rs`. It enables `rustc_attrs, fn_align`.

## Important APIs/Data Structures
Named items and implementation surfaces: `aligned_function`, `main`, `fields`, `Data`, `DataInvalid`, `struct`, `to`.
Attributes and feature gates: `feature`, `rustc_align`.

## Control Flow
Observed control-flow and semantic triggers: `loops and control-flow exits`.
Inline diagnostics/signals: `ERROR `#[rustc_align]` attribute cannot be used on struct fields`, `ERROR cannot find type `usize8` in this scope`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 30 source lines; 0 `async` tokens; 0 `.await` tokens; 6 attribute lines; 4 inline diagnostic markers.
