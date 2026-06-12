# Research: sources/rust/src/tools/rust-analyzer/lib/text-size/src/serde_impls.rs

## Purpose
This file provides optional serde implementations for `TextSize` and `TextRange`.

## Important APIs/Data Structures
`TextSize` serializes as its raw `u32`. `TextRange` serializes as a tuple of `(start, end)`.

## Control Flow
Deserializing `TextSize` reads a `u32` and converts it with `TextSize::from`. Deserializing `TextRange` reads `(start, end)`, checks `start <= end`, returns a custom serde error on invalid ordering, and otherwise calls `TextRange::new`.

## Dependencies
It depends on `serde::{Serialize, Serializer, Deserialize, Deserializer, de}` and crate-local `TextRange`/`TextSize`.

## Integration Points
The module is included only when the crate's `serde` feature is enabled. It matches the feature-gated test target declared in `Cargo.toml`.

## Risks
Changing the serialized shape would break compatibility with existing data. Deserialization depends on the public ordering invariant and rejects reversed ranges.

## Test/Build Signals
`tests/serde.rs` verifies token-level serialization for sizes and ranges and checks that reversed ranges deserialize with an error. Run with `cargo test -p text-size --features serde`.
