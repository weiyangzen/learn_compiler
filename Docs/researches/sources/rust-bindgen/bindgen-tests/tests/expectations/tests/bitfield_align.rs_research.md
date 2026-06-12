# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/bitfield_align.rs

## Purpose
This large snapshot verifies bitfield storage alignment, padding, and accessor generation across several C/C++ layouts.

## Important APIs/data structures
`__BindgenBitfieldUnit<Storage>` supplies byte-level and const-generic bit access. Struct `A` combines `_bindgen_align: [u32; 0]`, byte fields, and ten one-bit fields in `[u8; 2]`. `B` stores a 31-bit `foo` and one-bit `bar` in `[u8; 4]`. `C` mixes byte fields, a one-byte bitfield unit, and `baz: c_uint`. `Date1`, `Date2`, and `Date3` model date bitfields with `u16` alignment and differing padding/byte placement.

## Control flow
Helper methods iterate over bits and bytes with masks. Struct accessors are fixed-offset wrappers, and `new_bitfield_1` constructors populate backing storage.

## Dependencies
The file uses raw C integer types, const generics, pointer address macros, `transmute`, and layout assertions.

## Integration points
It is a golden output for ABI-sensitive bitfield layout and generated alignment shims.

## Risks
Off-by-one bit offsets, missing zero-length alignment fields, or wrong padding bytes would break ABI. Raw pointer accessors are unsafe and rely on valid object pointers.

## Test/build signals
Assertions enforce sizes, alignments, and offsets: for example `A` size 4/alignment 4 with `y` at offset 3, `B` size 4/alignment 4, `C` size 8/alignment 4 with `baz` at offset 4, and date structs size 4/alignment 2.
