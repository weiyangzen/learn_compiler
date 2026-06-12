# Research: sources/rust/src/tools/test-float-parse/Cargo.toml

## Purpose

This manifest defines the unpublished `test-float-parse` crate and library target used to validate Rust's float parser across deterministic generators, fuzz-like input, exact rational checking, and progress reporting.

## Important APIs and Data Structures

Important records are `[package]` with edition 2024 and `publish = false`, `[dependencies]` on `indicatif`, `num`, `rand`, `rand_chacha`, and `rayon`, `[lib] name = "test_float_parse"`, and a lint configuration that recognizes `cfg(target_has_reliable_f16)`.

## Control Flow

Cargo uses the manifest to build the library and binary. The binary parses CLI arguments, then calls the library runner; the library uses Rayon for parallel execution, `num` for exact rational arithmetic, and random crates for deterministic generators.

## Dependencies

Dependencies include terminal progress bars from `indicatif`, arbitrary precision arithmetic from `num`, random generation from `rand` and `rand_chacha`, and parallel iteration from `rayon`. The crate also depends on unstable compiler features through the Rust source tree toolchain.

## Integration Points

It integrates with the Rust tool suite as a specialized parser validation tool. The library target name lets `src/main.rs` import it as `test_float_parse`.

## Risks

The visible risk is dependency drift with `Cargo.lock`, which currently appears to pin an older and smaller graph. The use of unstable features and `target_has_reliable_f16` also means host/toolchain support affects builds.

## Test and Build Signals

Signals are `cargo metadata --locked`, `cargo check`, `cargo test`, and release-mode execution of `test-float-parse --list` or selected filters. Locked metadata is especially important after dependency edits.
