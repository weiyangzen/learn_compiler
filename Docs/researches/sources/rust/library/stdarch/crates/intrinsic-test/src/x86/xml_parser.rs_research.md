# Research: sources/rust/library/stdarch/crates/intrinsic-test/src/x86/xml_parser.rs

## Purpose

`x86/xml_parser.rs` parses Intel-style x86 intrinsic XML into the generator's common `Intrinsic` model.

## Important APIs/Data Structures

Important data structures are `Data`, `XMLIntrinsic`, and public `Parameter`; important functions are `get_xml_intrinsics`, `xml_to_intrinsic`, and the custom `string_to_u32` deserializer.

## Control Flow

`get_xml_intrinsics` deserializes XML, filters out SVML, MMX, MPX, and `__m64` cases, then maps entries through `xml_to_intrinsic`. The converter parses return and parameter types, maps immediate constraints, drops void non-pointer arguments, fixes some mask/vector bit lengths, updates SIMD lane counts, and returns an `Intrinsic<X86IntrinsicType>`.

## Dependencies

Dependencies are `quick_xml::de`, `serde`, `regex`, common `Argument`/`ArgumentList`/`Intrinsic`, `TypeKind`, x86 type parsing, and `map_constraints`.

## Integration Points

It feeds `X86ArchitectureTest::create`, which performs additional filtering and generation sampling.

## Risks

Risks include XML schema drift, `expect` panics on malformed input, broad filtering that removes overloads, mask heuristic assumptions, and silently skipping unsupported entries through `filter_map(...ok())`.

## Test/Build Signals

Build/test signals are successful parsing of Intel XML metadata and generated x86 tests for supported non-pointer, non-bfloat, non-void intrinsics.
