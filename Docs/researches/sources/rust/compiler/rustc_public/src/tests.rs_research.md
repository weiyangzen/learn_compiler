# Research: sources/rust/compiler/rustc_public/src/tests.rs

## Purpose
This file contains unit tests for JSON serialization of stable index-like handles in `rustc_public`.

## Important APIs/data structures
`check_serialize` serializes a value with `serde_json::to_string` and compares it with an expected JSON string. Tests cover `CrateNum`, `DefId`, `Layout`, `AllocId`, `Ty`, `TyConstId`, `MirConstId`, `Span`, `VariantIdx`, and `InstanceDef`.

## Control flow
Each test constructs a handle with either a direct tuple constructor plus `ThreadLocalIndex` or `IndexedVal::to_val`, serializes it, and asserts that the JSON representation is just the numeric index.

## Dependencies
The file depends on `serde_json`, `rustc_public_bridge::IndexedVal`, ABI, MIR allocation/mono handles, type handles, and crate-root handle exports.

## Integration points
These tests validate the serialization contract used by downstream stable-MIR consumers and by all handle types generated through index helper macros.

## Risks
The tests only cover serialization shape, not deserialization or semantic validity of handles. They also rely on test-only construction helpers that do not prove handles are valid in a compiler run.

## Test/build signals
Passing unit tests confirm numeric JSON serialization for all listed handles. Additional test coverage would be needed for compound structures and round-trip behavior if deserialization is introduced.
