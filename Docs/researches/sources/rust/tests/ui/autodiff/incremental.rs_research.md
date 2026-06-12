# Research: sources/rust/tests/ui/autodiff/incremental.rs

## Purpose
This build-pass UI test exercises the experimental autodiff attribute surface and compiler validation in `sources/rust/tests/ui/autodiff/incremental.rs`. It enables `autodiff`.

## Important APIs/Data Structures
Named items and implementation surfaces: `foo`, `main`.
Attributes and feature gates: `crate_type`, `feature`, `autodiff_reverse`.

## Control Flow
Observed control-flow and semantic triggers: `macros or macro expansion`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `std::autodiff::autodiff_reverse`.
Compile-test directives: `revisions: DEBUG RELEASE`, `[RELEASE] compile-flags: -Zautodiff=Enable,NoTT -C opt-level=3 -Clto=fat`, `[DEBUG] compile-flags: -Zautodiff=Enable,NoTT -Copt-level=0 -Clto=fat -Cdebuginfo=2 -Ccodegen-units=8`, `needs-enzyme`, `incremental`, `no-prefer-dynamic`, `build-pass`.

## Integration Points
This file connects to nightly feature gating.

## Risks
Key maintenance risks: attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 45 source lines; 0 `async` tokens; 0 `.await` tokens; 3 attribute lines; 0 inline diagnostic markers.
