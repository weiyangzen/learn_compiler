# Research: sources/rust/tests/ui/ffi-attrs/ffi_const2.rs

## Purpose
This UI test targets FFI-specific attributes and their gate or placement rules in `ffi_const2`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
functions: baz, main; attributes: feature(ffi_const, ffi_pure)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; unsafe blocks/items appear where the language feature requires them; inline diagnostic comments identify the intended failure points

## Dependencies
foreign ABI blocks C

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/ffi-attrs/ffi_const2.rs`; paired stderr baseline `sources/rust/tests/ui/ffi-attrs/ffi_const2.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario; unsafe constructs are intentional test inputs and should not be simplified away

## Test and Build Signals
expected diagnostics are encoded inline (1 diagnostic marker(s))

Feature attributes under test or enabled for setup: ffi_const, ffi_pure

Representative diagnostic markers: //~ ERROR `#[ffi_const]` function cannot be `#[ffi_pure]`
