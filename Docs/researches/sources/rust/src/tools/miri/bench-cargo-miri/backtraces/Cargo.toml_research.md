# Research: sources/rust/src/tools/miri/bench-cargo-miri/backtraces/Cargo.toml

## Purpose

`sources/rust/src/tools/miri/bench-cargo-miri/backtraces/Cargo.toml` defines the `backtraces` benchmark crate used by cargo-miri performance tests. The benchmark is extracted from a `backtrace` crate frame-conversion test and stresses stack tracing and symbol resolution.

## Important APIs and Data Structures

The key records are `[package]` with `name = "backtraces"`, version `0.1.0`, and edition `2021`, plus `[dependencies]`. `backtrace = "0.3.65"` is the sole dependency and supplies `Backtrace`, `BacktraceFrame`, and frame tracing support.

## Control Flow

Cargo reads this manifest, resolves the local benchmark package, then invokes the benchmark's `src/main.rs` through the cargo-miri wrapper. The file itself has declarative control flow through Cargo's package selection and dependency resolver.

## Dependencies

It depends on Cargo manifest semantics and the adjacent lockfile. Any listed crates are pulled from crates.io according to the lockfile.

## Integration Points

The manifest is an entry point for `./miri bench` and for direct `cargo +miri miri run --manifest-path ...` smoke testing of the benchmark.

## Risks

Risks are mostly benchmark drift: changing edition, dependencies, or package names can alter compile time, interpreter workload, or lockfile contents and make historical benchmark comparisons noisy.

## Test and Build Signals

Build signals are `cargo check --locked`, `cargo run --locked`, and `./miri bench --no-install` from the Miri tree. The lockfile should be regenerated only with intentional dependency changes.
