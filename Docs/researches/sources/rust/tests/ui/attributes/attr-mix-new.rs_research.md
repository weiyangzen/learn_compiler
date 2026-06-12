# Research: sources/rust/tests/ui/attributes/attr-mix-new.rs

## Purpose
This check-pass UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/attr-mix-new.rs`. It enables `rustc_attrs, globs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`.
Attributes and feature gates: `feature`, `rustc_dummy`.

## Control Flow
Observed control-flow and semantic triggers: The control path is minimal and exists mainly to trigger parsing or type-checking.
Inline diagnostics/signals: `^ WARN the `#![feature]` attribute can only be used at the crate root`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `check-pass`.

## Integration Points
This file connects to nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 11 source lines; 0 `async` tokens; 0 `.await` tokens; 3 attribute lines; 1 inline diagnostic markers.
