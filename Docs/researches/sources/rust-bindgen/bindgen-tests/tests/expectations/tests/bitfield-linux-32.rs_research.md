# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/bitfield-linux-32.rs

## Purpose
This snapshot verifies Linux 32-bit ABI bitfield layout for a struct containing an ordinary integer and packed bitfields.

## Important APIs/data structures
`Test` contains `foo: u64` and `_bitfield_1: __BindgenBitfieldUnit<[u8; 8]>`. Generated accessors expose `x` as a 56-bit `u64` field at offset 0 and `y` as an 8-bit `u64` field at bit offset 56.

## Control flow
The helper iterates over backing bytes for bit reads and writes. `Test` methods are fixed-offset wrappers, with `new_bitfield_1(x, y)` constructing the backing unit.

## Dependencies
The file uses raw pointer helpers, `transmute`, const generics, and standard layout checks.

## Integration points
It is a golden output for target-specific bitfield ABI behavior on Linux 32-bit configurations.

## Risks
Target ABI drift is the key risk. Packing after `foo` and the exact 56/8 split must match Clang's layout for the configured target.

## Test/build signals
Compilation validates accessor generation. Layout assertions, where present, ensure struct size, alignment, and field offsets match the target expectation.
