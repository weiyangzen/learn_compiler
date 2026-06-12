# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/allowlisted_item_references_no_copy.rs

## Purpose
This snapshot verifies that allowlisted referenced items are emitted without deriving `Copy` or `Clone` when those traits are disabled or inappropriate.

## Important APIs/data structures
`NoCopy` is a one-byte addressable `#[repr(C)]` struct deriving only `Debug` and `Default`. `AllowlistMe` contains `a: NoCopy` and also derives only `Debug` and `Default`.

## Control flow
There is no runtime control flow. The file consists of data declarations and layout assertions.

## Dependencies
The code depends on standard layout introspection and the generated `_address` convention for empty C/C++ records.

## Integration points
The file integrates with bindgen tests for allowlisted dependency emission and derive suppression.

## Risks
Accidentally deriving `Copy` or `Clone` would violate the test's trait surface. Trait changes can be observable even when layout remains unchanged.

## Test/build signals
Layout checks enforce size/alignment 1 for both structs and `AllowlistMe::a` offset 0. Snapshot comparison catches derive-list regressions.
