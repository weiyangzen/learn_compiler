# Research: sources/rust/library/stdarch/crates/intrinsic-test/src/arm/types.rs

## Purpose

`arm/types.rs` parses and renders ARM intrinsic types for C, Rust, and generated load expressions.

## Important APIs/Data Structures

It implements `IntrinsicTypeDefinition for ArmIntrinsicType` with `c_type`, `rust_type`, and `get_load_function`, and defines `ArmIntrinsicType::from_c` for C-style type strings.

## Control Flow

`from_c` handles pointers and const qualifiers, strips `_t`, splits vector encodings such as `uint8x16x2_t`, parses type kind, bit length, SIMD lanes, and vector rows, and constructs common `IntrinsicType` metadata. Rendering reverses that metadata into C/Rust type names and NEON load intrinsic names.

## Dependencies

Dependencies are common `IntrinsicType`, `TypeKind`, `Sign`, and the `IntrinsicTypeDefinition` trait.

## Integration Points

It is used by the ARM JSON parser and by the common C/Rust generators whenever they need signatures, scalar value arrays, or load calls.

## Risks

Risks include `todo!` cases for unusual shapes, target-specific type differences not encoded in the parser, pointer qualifier handling, and load-name generation for less common type kinds.

## Test/Build Signals

Build/test signals are generated ARM code compiling for scalar, vector, and multi-vector NEON types, with failures usually surfacing as unknown type parsing or missing load intrinsic names.
