# Research: sources/rust/tests/ui/autodiff/zst.rs

## Purpose
This build-pass UI test exercises the experimental autodiff attribute surface and compiler validation in `sources/rust/tests/ui/autodiff/zst.rs`. It enables `autodiff`.

## Important APIs/Data Structures
Named items and implementation surfaces: `f`, `fd`, `main`.
Attributes and feature gates: `feature`, `core::autodiff::autodiff_forward`.

## Control Flow
Observed control-flow and semantic triggers: `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `compile-flags: -Zautodiff=Enable -C opt-level=3 -Clto=fat`, `no-prefer-dynamic`, `needs-enzyme`, `build-pass`.

## Integration Points
This file connects to nightly feature gating.

## Risks
Key maintenance risks: attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 17 source lines; 0 `async` tokens; 0 `.await` tokens; 2 attribute lines; 0 inline diagnostic markers.
