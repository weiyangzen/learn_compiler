# Research: sources/rust/tests/ui/feature-gates/feature-gate-ffi_const.rs

## Purpose
This UI test verifies that the `ffi_const` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: foo

## Control Flow
top-level functions provide isolated compile-time fixtures rather than a complex runtime path; unsafe blocks/items appear where the language feature requires them; inline diagnostic comments identify the intended failure points

## Dependencies
foreign ABI blocks C

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-ffi_const.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-ffi_const.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario; unsafe constructs are intentional test inputs and should not be simplified away

## Test and Build Signals
expected diagnostics are encoded inline (1 diagnostic marker(s))

Representative diagnostic markers: //~ ERROR the `#[ffi_const]` attribute is an experimental feature
