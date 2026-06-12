# Research: sources/rust/library/stdarch/examples/Cargo.toml

## Purpose

This manifest defines the `stdarch_examples` crate. It packages runnable examples demonstrating `core_arch` intrinsics across x86/x86_64, Hexagon HVX, and wasm32, with `hex` selected as the default binary.

## Important APIs/Data Structures

- `[package]` declares `name = "stdarch_examples"`, version `0.0.0`, authors, description, edition `2024`, and `default-run = "hex"`.
- `[dependencies]` uses the local `core_arch` crate via `path = "../crates/core_arch"`, plus `quickcheck = "1.0"` and `rand = "0.8"`.
- `[[bin]]` entries register `hex.rs`, `connect5.rs`, and `gaussian.rs`.
- `[[example]]` registers `wasm.rs` as a `cdylib` example.

## Control Flow

Cargo uses this file to discover which source files build as binaries or examples. Running the package without a binary name selects `hex`. The `gaussian` binary is documented as Hexagon-only for its accelerated path, but it also contains a reference path for non-Hexagon targets. The `wasm` example is configured with `crate-type = ["cdylib"]`, which is appropriate for exported wasm functions.

## Dependencies

- `core_arch` is the local intrinsic surface under test/demo.
- `quickcheck` supports randomized correctness tests in `hex.rs`.
- `rand` supports move shuffling in `connect5.rs` and benchmark data generation in `hex.rs`.
- Target-specific toolchains are implicit for Hexagon and wasm builds.

## Integration Points

- The manifest integrates example programs with Cargo commands under the stdarch workspace.
- `default-run = "hex"` makes the hex encoder the default demonstration binary.
- `gaussian` is tied to `hexagon-unknown-linux-musl` for HVX-specific validation.
- `wasm` is exposed as an example cdylib for wasm host integration.

## Risks

- The crate relies on nightly-only features in several source files, so stable Cargo builds are not expected to work.
- `wasm.rs` as an example cdylib may require target-specific Cargo invocation rather than ordinary host execution.
- The comment marking `gaussian` as Hexagon-only can be misleading because the file includes a non-Hexagon reference main, while the accelerated behavior remains target-specific.
- Local `core_arch` path coupling means the examples build only from the repository layout that contains `../crates/core_arch`.

## Test/Build Signals

- `cargo +nightly run -p stdarch_examples --bin hex` exercises the default-style binary path.
- `cargo +nightly run -p stdarch_examples --bin connect5` runs the Gomoku demo.
- `cargo +nightly run -p stdarch_examples --bin gaussian` runs the reference Gaussian path on non-Hexagon targets.
- Hexagon Gaussian acceleration requires the target, HVX features, linker, and build-std settings documented in `gaussian.rs`.
- `hex.rs` includes tests and benches that depend on this manifest's `quickcheck` and `rand` dependencies.
