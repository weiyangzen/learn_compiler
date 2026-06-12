# Research: sources/rust/library/compiler-builtins/crates/musl-math-sys/Cargo.toml

## Purpose

This manifest defines the private `musl-math-sys` crate that builds a prefixed static library from musl math sources and exposes Rust bindings.

## Important APIs/Data Structures

The important settings are edition 2024, private publishing, dev dependency on `libm`, and build dependency on `cc` for compiling C sources.

## Control Flow

Cargo runs `build.rs` before compiling `src/lib.rs`; the build script prepares musl headers, compiles math sources, prefixes symbols, and emits link metadata.

## Dependencies

The manifest depends on workspace `cc` and uses the local musl source tree plus `c_patches` at build time.

## Integration Points

This crate integrates musl as a comparison and benchmark baseline for `libm-test`, `util`, and random benchmarks when the `build-musl` feature is enabled.

## Risks

The crate is highly build-environment sensitive: unsupported targets skip compilation, and missing musl sources cause build-time assertions.

## Test/Build Signals

Build signals are successful `cargo test -p musl-math-sys` on supported targets and successful dependent builds with `build-musl` enabled.
