# Research: sources/rust/src/tools/jsondoclint/Cargo.toml

## Purpose

Declares the `jsondoclint` tool that validates the structural consistency of rustdoc JSON files.

## Important APIs/Data Structures

The manifest sets edition 2021 and depends on `anyhow`, `clap`, `fs-err`, `rustc-hash`, local `rustdoc-json-types`, `serde`, and `serde_json`.

## Control Flow

Cargo builds the CLI plus validator, item-kind conversion, and JSON selector helper modules.

## Dependencies

Depends on the checked-in `rustdoc-json-types` schema crate, so schema changes compile-break the validator.

## Integration Points

Used by rustdoc JSON testing/CI to catch dangling ids and invalid item-kind relationships.

## Risks

Version drift between generated JSON and `FORMAT_VERSION` will cause runtime assertion failure.

## Test/Build Signals

Build signals are dependency resolution and compilation; runtime signals are no validation errors for valid rustdoc JSON.
