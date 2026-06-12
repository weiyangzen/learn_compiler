# Research: sources/rust/tests/ui/feature-gates/feature-gate-cfg-sanitizer_cfi.rs

## Purpose
This UI test verifies that the `cfg_sanitizer_cfi` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: foo, bar, main; attributes: cfg(sanitizer_cfi_generalize_pointers), cfg(sanitizer_cfi_normalize_integers)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-cfg-sanitizer_cfi.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-cfg-sanitizer_cfi.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
expected diagnostics are encoded inline (2 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR `cfg(sanitizer_cfi_generalize_pointers)` is experimental; //~^ ERROR `cfg(sanitizer_cfi_normalize_integers)` is experimental
