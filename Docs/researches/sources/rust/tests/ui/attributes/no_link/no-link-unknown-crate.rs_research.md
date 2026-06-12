# Research: sources/rust/tests/ui/attributes/no_link/no-link-unknown-crate.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/no_link/no-link-unknown-crate.rs`. It enables `plugin`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`.
Attributes and feature gates: `no_link`.

## Control Flow
Observed control-flow and semantic triggers: `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: `ERROR can't find crate`.

## Dependencies
Imports and external crates: `doesnt_exist`.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to cross-crate linkage through `extern crate`, nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 19 source lines; 0 `async` tokens; 0 `.await` tokens; 1 attribute lines; 1 inline diagnostic markers.
