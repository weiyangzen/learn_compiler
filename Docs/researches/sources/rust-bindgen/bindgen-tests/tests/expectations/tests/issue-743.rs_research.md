# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-743.rs

## Purpose
checks bitfield placement after pointer and bool fields with explicit padding.

## Important APIs/Data Structures
`__BindgenBitfieldUnit<Storage>`, struct `S { p, b, _bitfield_1, __bindgen_padding_0 }`, and accessors for `u`.

## Control Flow
`Default` zeroes the struct; `u` accessors read/write a 16-bit bitfield at offset zero inside the bitfield storage.

## Dependencies
depends on `c_void`, `c_uint`, pointer layout, and bindgen bitfield helper methods.

## Integration Points
integrates mixed pointer/bool/bitfield C layout into a Rust `repr(C)` struct.

## Risks
risk is padding or bool size assumptions, pointer-width ABI differences, and raw bitfield access unsafety.

## Test/Build Signals
layout constants assert size 16, alignment 8, pointer offset 0, and bool offset 8.
