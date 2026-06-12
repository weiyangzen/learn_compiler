# Research: sources/rust/tests/ui/fn/param-mismatch-foreign.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `param-mismatch-foreign`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
functions: foo, main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
foreign ABI blocks C

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/param-mismatch-foreign.rs`; paired stderr baseline `sources/rust/tests/ui/fn/param-mismatch-foreign.stderr`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario

## Test and Build Signals
expected diagnostics are encoded inline (4 diagnostic marker(s))

Representative diagnostic markers: //~^ NOTE function defined here; //~^ ERROR this function takes 3 arguments but 2 arguments were supplied; //~| NOTE argument #2 of type `u32` is missing; //~| HELP provide the argument
