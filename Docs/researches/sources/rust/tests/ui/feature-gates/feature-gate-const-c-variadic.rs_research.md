# Research: sources/rust/tests/ui/feature-gates/feature-gate-const-c-variadic.rs

## Purpose
This UI test verifies that the `c_variadic` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: main, foo; statics: unsafe; attributes: feature(c_variadic)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; unsafe blocks/items appear where the language feature requires them; inline diagnostic comments identify the intended failure points

## Dependencies
core/no_core surface

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-const-c-variadic.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-const-c-variadic.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario; unsafe constructs are intentional test inputs and should not be simplified away

## Test and Build Signals
expected diagnostics are encoded inline (2 diagnostic marker(s))

Feature attributes under test or enabled for setup: c_variadic

Representative diagnostic markers: //~^ ERROR c-variadic const function definitions are unstable; //~^ ERROR calling const c-variadic functions is unstable in constants
