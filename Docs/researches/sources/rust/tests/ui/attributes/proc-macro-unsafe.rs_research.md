# Research: sources/rust/tests/ui/attributes/proc-macro-unsafe.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/proc-macro-unsafe.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `f`, `main`.
Attributes and feature gates: `unsafe`.

## Control Flow
Observed control-flow and semantic triggers: `unsafe operations or unsafe attributes`.
Inline diagnostics/signals: `^ ERROR unnecessary `unsafe` on safe attribute`.

## Dependencies
Imports and external crates: `external_macro_use`.
Compile-test directives: `proc-macro: external-macro-use.rs`.

## Integration Points
This file connects to cross-crate linkage through `extern crate`, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery; unsafe checking and edition-sensitive unsafe-attribute rules are relevant.

## Test/Build Signals
Signals visible from the source: 9 source lines; 0 `async` tokens; 0 `.await` tokens; 1 attribute lines; 1 inline diagnostic markers.
