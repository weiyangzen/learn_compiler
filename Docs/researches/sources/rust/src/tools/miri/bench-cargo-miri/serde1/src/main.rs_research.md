# Research: sources/rust/src/tools/miri/bench-cargo-miri/serde1/src/main.rs

## Purpose

This benchmark deserializes a large embedded JSON object into a derived Rust struct to exercise serde and serde_json under Miri.

## Important APIs and Data Structures

Important items are the static `JSON: &str`, `#[derive(Deserialize)]`, `DeriveStruct { buffer: Vec<i16> }`, and `serde_json::from_str`. The data structure under test is a vector of signed 16-bit samples decoded from JSON.

## Control Flow

`main` calls `serde_json::from_str(JSON).unwrap()` once and binds the result to `DeriveStruct`, relying on serde derive-generated code to populate the `buffer` field.

## Dependencies

It depends on `serde`, `serde_derive`, `serde_json`, and standard allocation for `Vec<i16>`. The JSON payload is embedded in the source file.

## Integration Points

The file integrates with cargo-miri's dependency build path, proc-macro support for serde derive, and Miri's string parsing/allocation performance.

## Risks

The literal JSON is large and easy to churn accidentally. Because only successful parsing is asserted through `unwrap`, semantic changes inside the buffer are not otherwise checked.

## Test and Build Signals

Signals are successful parse completion under `cargo run --locked` and `./miri bench`. A malformed JSON edit will panic at `unwrap`.
