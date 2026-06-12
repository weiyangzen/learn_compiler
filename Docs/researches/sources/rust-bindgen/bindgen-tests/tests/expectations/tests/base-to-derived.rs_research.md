# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/base-to-derived.rs

## Purpose
This snapshot verifies a small inheritance-related case where bindgen must emit the correct base/derived type surface without producing invalid casts or relationships.

## Important APIs/data structures
The visible generated type is `false_type`, a one-byte addressable `#[repr(C)]` struct deriving `Debug`, `Default`, `Copy`, and `Clone`.

## Control flow
There is no runtime flow. The file contains layout assertions only.

## Dependencies
The file uses standard memory layout functions.

## Integration points
It is a golden output for C++ inheritance/type-trait processing in expectation tests.

## Risks
The small output is intentional. Emitting extra inherited machinery or omitting the address byte would indicate incorrect traversal or layout modeling.

## Test/build signals
Compile-time assertions require `false_type` size 1 and alignment 1. Snapshot comparison catches unexpected extra bindings.
