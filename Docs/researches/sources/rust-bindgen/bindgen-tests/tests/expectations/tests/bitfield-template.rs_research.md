# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/bitfield-template.rs

## Purpose
This snapshot verifies bitfield generation inside a templated C++ type.

## Important APIs/data structures
The generic struct `foo<T>` has a phantom `UnsafeCell<T>` marker, a normal `member: T`, and `_bitfield_1: __BindgenBitfieldUnit<[u8; 1]>`. It exposes boolean bitfield accessors `b`, `set_b`, raw pointer variants, and `new_bitfield_1(b)`.

## Control flow
The generated default zero-initializes the entire generic struct. Bitfield methods read and write an 8-bit storage range and transmute it to or from `bool`.

## Dependencies
The file uses `PhantomData`, `UnsafeCell`, `MaybeUninit`, const-generic bitfield helpers, and raw pointer address macros.

## Integration points
It is a golden output for combining template lowering with bitfield helper generation.

## Risks
Zeroing arbitrary `T` may be unsound if consumers use `Default` semantically. Boolean bitfield width and casts must remain consistent with source layout.

## Test/build signals
Compilation validates generic accessor generation and trait bounds. Snapshot comparison catches changes to phantom marker, bitfield width, and helper signatures.
