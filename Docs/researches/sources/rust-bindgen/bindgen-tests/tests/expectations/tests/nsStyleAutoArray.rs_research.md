# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/nsStyleAutoArray.rs

## Purpose

This expectation validates a reduced Mozilla auto-array binding with inheritance-like base fields and a nested enum. It checks that array wrapper structs and enum constants remain distinct.

## Important APIs and Data Structures

Structs include `nsTArray`, `nsStyleAutoArray`. Enums include `nsStyleAutoArray_WithSingleInitialElement`. Representation attributes observed: `C`, `i32`. Derive sets include `Debug, Copy, Clone`, `Debug, Copy, Clone, Hash, PartialEq, Eq`.  

## Control Flow

The file is declarative: constants, type aliases, structs, modules, and layout assertion blocks are evaluated at compile time rather than driving runtime behavior.

## Dependencies

It depends on Rust compiler support for bindgen-generated attributes and lint allowances. Zero-initializing defaults depend on `std::mem::MaybeUninit` and `ptr::write_bytes`.

## Integration Points

The file integrates with the bindgen expectation-test harness as a golden Rust snapshot.

## Risks

Zeroed defaults may be invalid for some semantic C++ objects even when they are useful for ABI snapshots.

## Test and Build Signals

A passing signal is that this exact generated Rust snapshot remains accepted by the bindgen test harness.
