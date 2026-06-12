# Research: sources/rust/src/tools/rust-analyzer/lib/text-size/tests/serde.rs

## Purpose
This feature-gated integration test validates serde serialization and deserialization for `TextSize` and `TextRange`.

## Important APIs/Data Structures
The test uses `serde_test` tokens to assert exact wire shape. `TextSize` is represented as `Token::U32`, and `TextRange` as a two-element tuple of `U32` tokens.

## Control Flow
`size_serialization` and `range_serialization` assert token sequences for several values. `invalid_range_deserialization` confirms valid ranges deserialize and reversed ranges produce the custom `"invalid range"` error.

## Dependencies
It depends on `serde_test`, `std::ops`, and `text_size::*`.

## Integration Points
The test target is declared in `Cargo.toml` with `required-features = ["serde"]`, directly exercising `src/serde_impls.rs`.

## Risks
Token-level tests intentionally lock the serialized shape. Any compatibility-breaking format change must update both implementation and tests.

## Test/Build Signals
Run with `cargo test -p text-size --features serde`. Failures point to serde impl or invariant-check changes.
