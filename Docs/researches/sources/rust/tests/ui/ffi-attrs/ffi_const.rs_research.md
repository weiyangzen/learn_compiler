# Research: sources/rust/tests/ui/ffi-attrs/ffi_const.rs

## Purpose
This UI test targets FFI-specific attributes and their gate or placement rules in `ffi_const`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
functions: foo, bar; macros: bar; statics: INT; attributes: feature(ffi_const)

## Control Flow
top-level functions provide isolated compile-time fixtures rather than a complex runtime path; macro expansion is part of the exercised flow; unsafe blocks/items appear where the language feature requires them; inline diagnostic comments identify the intended failure points

## Dependencies
foreign ABI blocks C

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/ffi-attrs/ffi_const.rs`; paired stderr baseline `sources/rust/tests/ui/ffi-attrs/ffi_const.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario; unsafe constructs are intentional test inputs and should not be simplified away

## Test and Build Signals
expected diagnostics are encoded inline (4 diagnostic marker(s))

Feature attributes under test or enabled for setup: ffi_const

Representative diagnostic markers: //~ ERROR attribute cannot be used on; //~ ERROR unsafe attribute used without unsafe
