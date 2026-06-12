# Research: sources/rust/tests/ui/autodiff/visibility.rs

## Purpose
This check-pass UI test exercises the experimental autodiff attribute surface and compiler validation in `sources/rust/tests/ui/autodiff/visibility.rs`. It enables `autodiff`.

## Important APIs/Data Structures
Named items and implementation surfaces: `foo`.
Attributes and feature gates: `crate_type`, `feature`, `cfg`, `autodiff_forward`.

## Control Flow
Observed control-flow and semantic triggers: The control path is minimal and exists mainly to trigger parsing or type-checking.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `std::autodiff::autodiff_forward`, `my_macro::autodiff_forward`, `my_macro`.
Compile-test directives: `ignore-enzyme`, `revisions: std_autodiff no_std_autodiff`, `only-nightly`, `[no_std_autodiff] check-pass`, `proc-macro: my_macro.rs`.

## Integration Points
This file connects to cross-crate linkage through `extern crate`, nightly feature gating.

## Risks
Key maintenance risks: attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 16 source lines; 0 `async` tokens; 0 `.await` tokens; 4 attribute lines; 0 inline diagnostic markers.
