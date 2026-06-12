# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-1977-larger-arrays.rs

## Purpose
checks bindgen output for large fixed-size arrays and generic structs containing arrays.

## Important APIs/Data Structures
struct `S` with `[u8; 33]`, generic struct `ST<T>` with `[T; 33]`, and a custom zeroed `Default` for `S`.

## Control Flow
there is no runtime control flow beyond `Default`, which zero-initializes `S` through `MaybeUninit` and `write_bytes`.

## Dependencies
uses `std::mem::MaybeUninit` and `std::ptr::write_bytes`; otherwise standalone.

## Integration Points
guards array emission in generated Rust where arrays larger than older derive limits need to remain representable.

## Risks
risks include invalid zero initialization if a future field stops being plain data and trait-derive behavior changing for larger arrays.

## Test/Build Signals
layout constants assert `S` size 33, alignment 1, and array offset 0; generic `ST<T>` is compile-checked by type emission.
