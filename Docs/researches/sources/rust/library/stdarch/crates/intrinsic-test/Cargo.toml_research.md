# Research: sources/rust/library/stdarch/crates/intrinsic-test/Cargo.toml

## Purpose

`Cargo.toml` defines the `intrinsic-test` generator crate used to produce Rust and C comparison tests for architecture intrinsics.

## Important APIs/Data Structures

Important metadata includes package name `intrinsic-test`, edition 2024, MIT/Apache licensing, and dependencies on `serde`, `serde_json`, `clap`, `log`, `pretty_env_logger`, `rayon`, `diff`, `itertools`, `quick-xml`, `serde-xml-rs`, and `regex`.

## Control Flow

Cargo uses this manifest to build the CLI binary. The source code then reads intrinsic metadata, generates C wrappers and Rust crates, and relies on the listed parser, CLI, logging, parallelism, and XML/JSON dependencies.

## Dependencies

Dependencies are external crates from the manifest and local source modules under `src/arm`, `src/x86`, and `src/common`.

## Integration Points

This manifest is the build entry for all listed `intrinsic-test` modules and controls which parser/generator APIs are available to them.

## Risks

Risks include dependency version drift, edition compatibility, and unused or duplicate XML crates adding maintenance burden.

## Test/Build Signals

Build signals are `cargo check` or `cargo run` for this crate, successful Clap derive expansion, and parser compilation against `quick-xml` 0.37.5 and `serde` derive.
