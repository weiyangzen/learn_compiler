# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/jsval_layout_opaque.rs

## Purpose
models SpiderMonkey `JS::Value` layout with opaque bitfield helpers, value tags, unions, and payload views.

## Important APIs/Data Structures
`__BindgenBitfieldUnit<Storage>`, constants `JSVAL_TAG_SHIFT`, masks, enums `JSValueType`, `JSValueTag`, `JSValueShiftedTag`, `JSWhyMagic`, union `jsval_layout`, nested payload/debug structs, and `Value`.

## Control Flow
bitfield accessors split the 64-bit debug view into a 47-bit payload and 17-bit tag; unions expose alternate integer, pointer, double, and word views.

## Dependencies
depends on Rust unions, raw pointers, `c_void`, endian-aware bitfield code, and zero-initializing defaults.

## Integration Points
integrates a key SpiderMonkey ABI representation into bindgen expectation tests, especially opaque value layout and tag constants.

## Risks
risks include endian/tag bit placement, unsafe union access, invalid zero defaults, pointer-width assumptions, and enum repr drift.

## Test/Build Signals
layout constants assert 8-byte `jsval_layout` and `Value` ABI plus nested payload union sizes; accessor compilation covers the tag/payload split.
