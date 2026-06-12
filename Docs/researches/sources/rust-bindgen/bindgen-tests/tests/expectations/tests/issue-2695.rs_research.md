# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-2695.rs

## Purpose
checks `repr(C, packed(2))` layout for a struct with an `c_ulong` followed by three chars and explicit padding.

## Important APIs/Data Structures
struct `Test { x: c_ulong, a: c_char, b: c_char, c: c_char, __bindgen_padding_0: u8 }`.

## Control Flow
no runtime flow; the file is purely an ABI layout snapshot.

## Dependencies
depends on `std::os::raw::{c_ulong, c_char}` and Rust packed representation.

## Integration Points
pins bindgen's translation of two-byte packing and tail padding.

## Risks
risk is misaligned reads from packed fields or incorrect offsets after the 8-byte `c_ulong`.

## Test/Build Signals
layout constants assert size 12, alignment 2, and offsets 0, 8, 9, and 10.
