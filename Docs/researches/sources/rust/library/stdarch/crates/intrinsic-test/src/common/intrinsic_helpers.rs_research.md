# Research: sources/rust/library/stdarch/crates/intrinsic-test/src/common/intrinsic_helpers.rs

## Purpose

`common/intrinsic_helpers.rs` defines shared intrinsic type metadata, type categories, scalar value generation, and the trait architecture-specific types must implement.

## Important APIs/Data Structures

Important types are `Sign`, `TypeKind`, `IntrinsicType`, and trait `IntrinsicTypeDefinition`. Key methods parse and display type kinds, compute prefixes, lane/vector counts, pointer/SIMD status, inner size, and deterministic value arrays through `populate_random`.

## Control Flow

`TypeKind::from_str` maps metadata strings from ARM JSON and x86 XML into common categories. `IntrinsicType::populate_random` emits Rust literal arrays for integer, float, mask, poly, char, and vector cases using `value_for_array`, including signed two's-complement rendering and `fN::from_bits` for floats.

## Dependencies

Dependencies are `itertools`, `Indentation`, `values::value_for_array`, and standard parsing/formatting traits.

## Integration Points

It is the shared contract between architecture-specific type parsers and generic C/Rust generators; ARM and x86 wrappers implement `IntrinsicTypeDefinition` on top of it.

## Risks

Risks include `unimplemented!` paths for unsupported type shapes, assumptions about scalar bit widths, NaN and signed-value literal generation, and treating some non-SIMD vectors as 32-bit lanes for test data.

## Test/Build Signals

Build/test signals are successful generated static input arrays and architecture-specific implementations compiling for all parsed intrinsic types.
