# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/allowlist_vars.rs

## Purpose
This expectation verifies allowlisting of constant-like variables/macros without requiring associated types or functions.

## Important APIs/data structures
The public API is four constants: `NONE: u32 = 0`, `FOO: u32 = 5`, `FOOB: i32 = -2`, and `FOOBAR: i32 = -10`.

## Control flow
There is no control flow. All values are compile-time Rust constants.

## Dependencies
The file has no external dependencies beyond primitive Rust integer types.

## Integration points
This snapshot integrates with tests that confirm bindgen's variable allowlist filters produce only matching global constants.

## Risks
Signedness is the main risk. `FOOB` and `FOOBAR` must remain `i32` so negative values are represented correctly, while `NONE` and `FOO` remain unsigned.

## Test/build signals
The file type-checks as a standalone constants-only binding. Snapshot comparison catches changes to names, integer widths, signedness, or values.
