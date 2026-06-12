# Research: sources/rust/tests/ui/attributes/z-crate-attr/inner-attr.rs

## Purpose
This diagnostic UI test exercises crate-attribute parsing and injection behavior in `sources/rust/tests/ui/attributes/z-crate-attr/inner-attr.rs`. It enables `foo`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: The control path is minimal and exists mainly to trigger parsing or type-checking.
Inline diagnostics/signals: `? ERROR expected identifier, found `#``.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `compile-flags: -Zcrate-attr=#![feature(foo)]`.

## Integration Points
This file connects to nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates.

## Test/Build Signals
Signals visible from the source: 5 source lines; 0 `async` tokens; 0 `.await` tokens; 0 attribute lines; 1 inline diagnostic markers.
