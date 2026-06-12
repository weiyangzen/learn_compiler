# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/bitfield-32bit-overflow.rs

## Purpose
This large snapshot verifies bitfield generation when many one-bit fields overflow a 32-bit storage unit. It ensures bindgen can represent at least 33 `char` bitfields without truncation.

## Important APIs/data structures
The helper `__BindgenBitfieldUnit<Storage>` provides bit-level `get_bit`, `set_bit`, `get`, `set`, and const-generic raw accessors. `MuchBitfield` stores `_bitfield_1: __BindgenBitfieldUnit<[u8; 5]>`, exposing accessors `m0` through `m32`, setters, raw pointer variants, and `new_bitfield_1`.

## Control flow
The helper methods iterate through bytes and bit ranges, applying masks and shifts. Struct methods are thin wrappers over const-generic bit offsets.

## Dependencies
The file uses `std::mem::transmute`, pointer address macros, raw C `c_char`, and standard layout assertions.

## Integration points
It is a golden output for C bitfield lowering and overflow past a 32-bit boundary.

## Risks
Bit ordering, byte indexing, and sign/width casts are fragile. Any off-by-one around `m32` would corrupt the final storage byte.

## Test/build signals
Assertions require `MuchBitfield` size 5 and alignment 1. Compilation validates all 33 accessor pairs and the five-byte backing storage.
