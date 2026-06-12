# Research: sources/rust/tests/ui/attributes/unstable_removed.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/unstable_removed.rs`. It enables `old_feature, concat_idents`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`.
Attributes and feature gates: `feature`, `unstable_removed`.

## Control Flow
Observed control-flow and semantic triggers: The control path is minimal and exists mainly to trigger parsing or type-checking.
Inline diagnostics/signals: `^ ERROR: feature `old_feature` has been removed`, `^ ERROR: feature `concat_idents` has been removed`, `^ ERROR: stability attributes may not be used outside of the standard library`.

## Dependencies
Imports and external crates: `unstable_removed_feature`.
Compile-test directives: `aux-build:unstable_removed_feature.rs`.

## Integration Points
This file connects to cross-crate linkage through `extern crate`, compiletest auxiliary build, nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 19 source lines; 0 `async` tokens; 0 `.await` tokens; 3 attribute lines; 3 inline diagnostic markers.
