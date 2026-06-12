# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/anon_enum_allowlist_item.rs

## Purpose
This snapshot verifies a narrower allowlist mode where anonymous enum values are emitted as integer constants rather than a Rust enum.

## Important APIs/data structures
`NODE_FLAG_FOO` and `NODE_FLAG_BAR` are constants of type `_bindgen_ty_1`, with values 0 and 1. `_bindgen_ty_1` is a type alias to `std::os::raw::c_uint`.

## Control flow
There is no runtime control flow.

## Dependencies
The only dependency is `std::os::raw::c_uint`.

## Integration points
This file is a golden output for anonymous enum allowlisting where the ABI surface is integer constants.

## Risks
The alias must match the C enum's underlying representation. Changing to a Rust enum would alter pattern matching and trait behavior for consumers.

## Test/build signals
Successful compilation confirms constants and alias are valid. Snapshot comparison catches name, value, and representation changes.
