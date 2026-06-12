# Research: sources/rust/library/stdarch/crates/stdarch-verify/Cargo.toml

## Purpose

This manifest defines `stdarch-verify`, a procedural macro crate used by verification tests to discover stdarch intrinsic signatures from source files.

## Important APIs/Data Structures

The crate is configured as a proc macro library with `test = false`. Its runtime dependencies are `proc-macro2`, `quote`, and `syn` with the `full` feature for parsing Rust source files. Dev dependencies support verification fixtures that compare extracted metadata against external intrinsic descriptions.

## Control Flow

Cargo builds the crate as a proc macro. The build script registers rerun triggers for architecture source files, and tests use dev dependencies such as `serde_json` and `quick-xml` to parse reference datasets.

## Dependencies

Core dependencies are `syn`, `quote`, and `proc-macro2`. Dev dependencies are `serde` with derive support, `serde_json`, and `quick-xml` with serialization and overlapped-list support.

## Integration Points

The proc macros are consumed by tests such as `tests/arm.rs` to produce static `Function` arrays at compile time. The build script integrates with Cargo change detection so source edits in `core_arch` retrigger verification builds.

## Risks

Because the crate parses Rust syntax rather than using rustdoc or compiler metadata, unsupported type syntax or path shapes can cause macro panics. Dev dependency versions influence external reference parsing, so updates should be validated against the verification tests.

## Test/Build Signals

Successful proc macro compilation checks the parser implementation. Running crate tests exercises macro expansion against actual `core_arch` sources and reference data; failures usually identify unsupported types, missing tests, signature mismatches, or stale reference parsing.
