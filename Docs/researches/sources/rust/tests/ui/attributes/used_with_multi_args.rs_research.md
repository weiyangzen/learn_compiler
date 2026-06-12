# Research: sources/rust/tests/ui/attributes/used_with_multi_args.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/used_with_multi_args.rs`. It enables `used_with_arg`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`, `mut`.
Attributes and feature gates: `feature`, `used`.

## Control Flow
Observed control-flow and semantic triggers: The control path is minimal and exists mainly to trigger parsing or type-checking.
Inline diagnostics/signals: `ERROR malformed `used` attribute input`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 6 source lines; 0 `async` tokens; 0 `.await` tokens; 2 attribute lines; 1 inline diagnostic markers.
