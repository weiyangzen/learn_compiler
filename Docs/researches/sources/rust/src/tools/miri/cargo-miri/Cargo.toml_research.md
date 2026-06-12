# Research: sources/rust/src/tools/miri/cargo-miri/Cargo.toml

## Purpose

`Cargo.toml` defines the `cargo-miri` wrapper binary, which makes `cargo miri run/test/setup/clean` orchestrate Miri sysroots, Cargo builds, rustc wrapper phases, and test runners.

## Important APIs and Data Structures

Important records are `[package]`, `[[bin]] name = "cargo-miri" path = "src/main.rs"`, runtime dependencies (`directories`, `rustc_version`, `serde_json`, `cargo_metadata`, `rustc-build-sysroot`, `serde` with derive), and build dependency `rustc_tools_util`.

## Control Flow

Cargo builds `src/main.rs` as a binary with no unit or doc tests. At runtime, the binary dispatches through phase modules; the manifest's dependencies support metadata queries, JSON serialization, sysroot building, and version embedding.

## Dependencies

It depends on Cargo, serde/serde_json, rustc version discovery, sysroot-building support, and `rustc_tools_util` in the build script.

## Integration Points

This manifest integrates with the main Miri crate as the cargo-facing frontend and with `./miri install`, CI, and Rustup-style `cargo +miri miri ...` workflows.

## Risks

Dependency updates can affect command-line behavior, metadata parsing, or sysroot caching. The serde version comment warns about avoiding unreproducible binary blobs, so serde updates should be intentional.

## Test and Build Signals

Signals are `cargo check --locked`, building `cargo-miri`, `cargo miri setup --print-sysroot`, and the `test-cargo-miri` suite invoked from CI.
