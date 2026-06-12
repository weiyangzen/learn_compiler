# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/bitfield-large.rs

## Purpose
This snapshot verifies bindgen support for very large bitfields, including 128-bit and split 80-bit fields backed by 16 bytes of storage.

## Important APIs/data structures
`__BindgenBitfieldUnit<Storage>` provides generic bit access. `HasBigBitfield` is `#[repr(C)]`, `#[repr(align(16))]`, and stores one 128-bit field `x` in `[u8; 16]`. `HasTwoBigBitfields` stores two logical large fields in the same 16-byte backing unit.

## Control flow
Accessor methods call const-generic bitfield helpers with fixed offsets and widths. Constructors initialize backing storage by setting each field.

## Dependencies
The file uses `i128`, `u128`, `transmute`, const generics, pointer raw accessors, and layout assertions.

## Integration points
It is a golden output for large C/C++ bitfield lowering and alignment preservation.

## Risks
The generated setters cast large values down through `u64` in helper calls, which is an important edge to monitor for high-bit preservation. Alignment must remain 16.

## Test/build signals
Assertions enforce 16-byte size and 16-byte alignment for the large bitfield structs. Compilation validates 128-bit accessor signatures.
