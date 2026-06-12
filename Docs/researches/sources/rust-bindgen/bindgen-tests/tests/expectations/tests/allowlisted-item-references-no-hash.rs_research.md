# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/allowlisted-item-references-no-hash.rs

## Purpose
This snapshot verifies that an allowlisted item can reference a type that does not derive `Hash`, without forcing `Hash` onto the generated reference graph.

## Important APIs/data structures
`NoHash` is a one-byte addressable `#[repr(C)]` struct deriving `Debug`, `Default`, `Copy`, and `Clone`. `AllowlistMe` is a `#[repr(C)]` wrapper with one field `a: NoHash` and the same derives.

## Control flow
There is no runtime control flow. Compile-time assertions validate both layouts.

## Dependencies
The file depends on standard layout APIs and `offset_of!`. It has no external crate dependencies.

## Integration points
This file is a golden output for allowlisted reference emission and derive propagation rules.

## Risks
Incorrect derive propagation could add `Hash` and change trait behavior expected by this test. Omitting `NoHash` would break the `AllowlistMe` field type.

## Test/build signals
Assertions require `NoHash` and `AllowlistMe` to be size 1, alignment 1, with `AllowlistMe::a` at offset 0.
