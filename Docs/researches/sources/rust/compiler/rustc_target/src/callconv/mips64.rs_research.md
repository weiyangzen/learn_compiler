# Research: sources/rust/compiler/rustc_target/src/callconv/mips64.rs

## Purpose
Implements MIPS n64 ABI classification, including 64-bit integer extension, aggregate return registers, special float-struct handling, argument padding, and aggregate chunk coercion.

## Important APIs/Data Structures
- `extend_integer_width_mips`: sign-extends unsigned 32-bit scalars on 64-bit MIPS, otherwise uses normal extension.
- `float_reg`: recognizes `f32`/`f64` fields for special return handling.
- `classify_ret`: returns small float-field structs in FPRs, other <=128-bit aggregates in `i64` chunks, larger aggregates indirectly.
- `classify_arg`: builds up to eight prefix registers for aligned double fields, then a uniform `i64` rest.

## Control Flow
Return classification skips unsized returns. Non-aggregates extend to 64 bits. Aggregates up to 128 bits try exact one/two float-field struct handling, otherwise cast to uniform `i64`; larger ones become indirect and consume hidden pointer offset. Arguments compute alignment and padding from the running offset; arrays are indirect, unions are integer chunks, structs can place aligned `f64` fields in prefix FPRs.

## Dependencies
Uses `rustc_abi` layout forms (`BackendRepr`, `FieldsShape`, `Float`, `Primitive`, `Reg`, `Size`) and shared `ArgAbi`, `ArgExtension`, `CastTarget`, `PassMode`, `Uniform`.

## Integration Points
Called for `Arch::Mips64` and `Mips64r6`. It shares the offset/padding concept with `callconv/mips.rs`.

## Risks
The special FPR handling only applies to structures, not unions or arrays. Prefix construction is limited to eight chunks. Sign-extending unsigned `u32` is unusual but ABI-mandated here.

## Test/Build Signals
Tests should cover one/two float-field struct returns, array indirect passing, aligned double fields in structs, padding, >128-bit aggregate returns, and unsigned `u32` sign extension.
