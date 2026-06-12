# Research: sources/rust/tests/ui/attributes/auxiliary/unstable_removed_feature.rs

## Purpose
This compile-pass UI test exercises auxiliary crate behavior used by attribute UI tests in `sources/rust/tests/ui/attributes/auxiliary/unstable_removed_feature.rs`. It enables `staged_api`.

## Important APIs/Data Structures
Named items and implementation surfaces: The file is intentionally small and uses inline expressions or attributes more than named APIs.
Attributes and feature gates: `feature`, `stable`, `unstable_removed`.

## Control Flow
Observed control-flow and semantic triggers: The control path is minimal and exists mainly to trigger parsing or type-checking.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to auxiliary crate/module consumed by neighboring UI tests, nightly feature gating.

## Risks
Key maintenance risks: attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 9 source lines; 0 `async` tokens; 0 `.await` tokens; 3 attribute lines; 0 inline diagnostic markers.
