# Research: sources/rust/src/rustdoc-json-types/Cargo.toml

## Purpose
This manifest defines the `rustdoc-json-types` crate, which publishes the schema types for rustdoc's JSON output.

## Important APIs/Data Structures
The library target uses `lib.rs`. Features include default `rustc-hash` and optional `rkyv_0_8`. Dependencies include `serde`, `serde_derive`, optional `rustc-hash`, and optional `rkyv`; dev-dependencies include `serde_json` and `bincode`.

## Control Flow
There is no runtime control flow. Cargo feature selection determines whether the crate uses `FxHashMap` and whether rkyv archive/serialize/deserialize derives are enabled.

## Dependencies
The crate depends on serde for JSON schema serialization, optional rustc-hash for faster maps, and optional rkyv for zero-copy archived access.

## Integration Points
Rustdoc's JSON output code and external tooling use this crate as the public type contract for `--output-format json`.

## Risks
Feature flags affect generated trait impls and map behavior. Changes to dependencies, defaults, or feature names can break downstream consumers or rustdoc integration.

## Test/Build Signals
The manifest supports normal tests through `serde_json`/`bincode` and feature-gated rkyv tests in `tests.rs`.
