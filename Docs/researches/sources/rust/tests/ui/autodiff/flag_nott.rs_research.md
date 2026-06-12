# Research: sources/rust/tests/ui/autodiff/flag_nott.rs

## Purpose
This check-pass UI test exercises the experimental autodiff attribute surface and compiler validation in `sources/rust/tests/ui/autodiff/flag_nott.rs`. It enables `autodiff`.

## Important APIs/Data Structures
Named items and implementation surfaces: `square`, `main`.
Attributes and feature gates: `feature`, `autodiff_reverse`.

## Control Flow
Observed control-flow and semantic triggers: The control path is minimal and exists mainly to trigger parsing or type-checking.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `std::autodiff::autodiff_reverse`.
Compile-test directives: `compile-flags: -Zautodiff=Enable,NoTT`, `needs-enzyme`, `check-pass`.

## Integration Points
This file connects to nightly feature gating.

## Risks
Key maintenance risks: attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 19 source lines; 0 `async` tokens; 0 `.await` tokens; 2 attribute lines; 0 inline diagnostic markers.
