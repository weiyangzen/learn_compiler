# Research: sources/rust/library/stdarch/crates/stdarch-gen-arm/Cargo.toml

## Purpose

`stdarch-gen-arm/Cargo.toml` defines the ARM intrinsic-generation helper crate.

## Important APIs/Data Structures

Important manifest data includes package name `stdarch-gen-arm`, edition 2024, MIT/Apache licensing, and dependencies on `itertools`, `proc-macro2`, `quote`, `regex`, `serde`, `serde_with`, `serde_yaml`, and `walkdir`.

## Control Flow

Cargo uses the manifest to compile the generator crate that likely reads ARM metadata, walks files, parses YAML/regex patterns, and emits Rust code through token-stream and quote utilities.

## Dependencies

Dependencies are the listed crates and this crate's source files outside the current work item.

## Integration Points

It integrates with the broader stdarch toolchain as an ARM code-generation utility adjacent to, but separate from, `intrinsic-test`.

## Risks

Risks include dependency version drift, YAML schema changes, and generator output compatibility with current `core_arch` APIs.

## Test/Build Signals

Build signals are `cargo check` for the crate and successful generator runs in the stdarch workflow that consume YAML metadata and produce expected ARM intrinsic code.
