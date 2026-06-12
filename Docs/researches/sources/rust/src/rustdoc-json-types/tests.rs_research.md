# Research: sources/rust/src/rustdoc-json-types/tests.rs

## Purpose
This file tests serialization roundtrips for representative `rustdoc-json-types` schema values.

## Important APIs/Data Structures
The base tests construct `ItemEnum::Struct` and `ItemEnum::Union` values using `Struct`, `StructKind`, `Union`, and `Generics`. The feature-gated `rkyv` module exercises `Id`, recursive `Type` variants, `Path`, `GenericArgs`, `GenericArg`, `FunctionPointer`, `FunctionSignature`, and `FunctionHeader`.

## Control Flow
Each base test serializes a value to JSON with `serde_json`, deserializes it, and asserts equality; then it repeats the roundtrip through `bincode`. With `rkyv_0_8`, `test_rkyv_roundtrip` calls a generic helper that serializes into aligned bytes, validates/accesses the archived value, deserializes it, and checks equality.

## Dependencies
The tests depend on `serde_json`, `bincode`, and, behind the feature flag, rkyv high-level serializers, validators, bytecheck, and archive traits.

## Integration Points
These tests protect the public JSON schema crate from breaking common serialization formats and validate the complex rkyv annotations in `lib.rs`.

## Risks
The tests cover representative structures, not every schema variant. Feature-gated rkyv coverage only runs when `rkyv_0_8` is enabled.

## Test/Build Signals
Two always-on `#[test]` functions cover serde and bincode. One feature-gated test covers rkyv roundtrips across several recursive schema shapes.
