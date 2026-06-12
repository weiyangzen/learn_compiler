# Research: sources/rust/library/stdarch/crates/intrinsic-test/src/arm/json_parser.rs

## Purpose

`arm/json_parser.rs` parses ARM Neon intrinsic metadata from JSON into the generator's common `Intrinsic` model.

## Important APIs/Data Structures

Important structures are `ReturnType`, `ArgPrep`, and `JsonIntrinsic`; important functions are `get_neon_intrinsics`, `json_to_intrinsic`, and `TryFrom<ArgPrep> for Constraint`.

## Control Flow

`get_neon_intrinsics` deserializes a JSON array, keeps `SIMD_ISA == "Neon"`, and maps each entry through `json_to_intrinsic`. That converter sanitizes names, parses return and argument types, maps argument preparation metadata into immediate constraints, marks `imm*` arguments as constant, and preserves architecture tags.

## Dependencies

Dependencies are `serde`, `serde_json`, `HashMap`, `ArmIntrinsicType::from_c`, common `Argument`, `ArgumentList`, `Constraint`, and `Intrinsic`.

## Integration Points

It feeds `ArmArchitectureTest::create`, which sorts, deduplicates, filters, samples, and then passes the resulting intrinsics to the common C/Rust generators.

## Risks

Risks include `expect` panics on malformed JSON, narrow argument declaration parsing, metadata removal by argument name, and immediate-range inclusivity assumptions.

## Test/Build Signals

Build/test signals are successful parsing of the ARM source JSON and generated tests that include constrained immediate specializations and skip unsupported non-Neon entries.
