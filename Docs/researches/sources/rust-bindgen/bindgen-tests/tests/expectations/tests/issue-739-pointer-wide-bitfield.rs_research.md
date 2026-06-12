# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-739-pointer-wide-bitfield.rs

## Purpose
validates bitfields as wide as pointer-sized C unsigned longs and a 32-byte storage unit.

## Important APIs/Data Structures
`__BindgenBitfieldUnit<Storage>`, struct `Foo`, accessors for `m_bitfield`, `m_bar`, `foo`, and `bar`, plus `new_bitfield_1`.

## Control Flow
all field access flows through endian-aware bitfield get/set helpers with const offsets 0, 64, 128, and 192.

## Dependencies
depends on `std::os::raw::c_ulong`, core pointer operations, and byte-level storage manipulation.

## Integration Points
integrates bindgen's wide-bitfield lowering with Rust accessor generation.

## Risks
risk is 64-bit width handling, platform `c_ulong` width assumptions, unsafe raw access, and endian correctness.

## Test/Build Signals
layout checks assert `Foo` size 32 and alignment 8; accessor compilation covers 64-bit bitfield paths.
