# Research: sources/rust/tests/ui/attributes/malformed-no-std.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/malformed-no-std.rs`. It enables `no_core`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`.
Attributes and feature gates: `feature`, `no_std`, `no_core`, `deny`.

## Control Flow
Observed control-flow and semantic triggers: The control path is minimal and exists mainly to trigger parsing or type-checking.
Inline diagnostics/signals: `^ ERROR malformed `no_std` attribute input`, `| WARN unused attribute`, `^ ERROR malformed `no_core` attribute input`, `| ERROR multiple `no_core` attributes`, `^ ERROR crate-level attribute should be an inner attribute: add an exclamation mark:`.

## Dependencies
Imports and external crates: `core`, `std`.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to cross-crate linkage through `extern crate`, nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 29 source lines; 0 `async` tokens; 0 `.await` tokens; 10 attribute lines; 12 inline diagnostic markers.
