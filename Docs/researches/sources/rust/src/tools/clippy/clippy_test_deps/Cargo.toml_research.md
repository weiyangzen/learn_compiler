# Research: sources/rust/src/tools/clippy/clippy_test_deps/Cargo.toml

## Purpose
This manifest defines a tiny helper crate that exposes selected external dependencies for Clippy UI tests.

## Important APIs/Data Structures
The `[package]` section declares `clippy_test_deps` version `0.1.0` with edition `2021`. The `[dependencies]` section lists crates commonly needed by tests: `libc`, `regex`, `serde` with `derive`, `quote`, `syn` with `full`, `futures`, `parking_lot`, `tokio` with `io-util`, and `itertools`.

## Control Flow
The manifest has no runtime control flow. Cargo reads it to construct the dependency graph and package metadata.

## Dependencies
All dependencies are normal crates.io dependencies. The manifest also has an empty `[workspace]` section, making the crate its own workspace rather than a member of the surrounding rustc workspace.

## Integration Points
Clippy UI tests can reference these dependencies without each test needing its own dependency management. The manifest pairs with `Cargo.lock` for reproducible versions.

## Risks
Adding dependencies here increases the test dependency surface and may affect lockfile size and build time. Removing or changing versions can break UI tests that assume specific crate APIs.

## Test/Build Signals
The expected signal is that `cargo build` for this helper crate resolves and compiles. Changes should be accompanied by a regenerated lockfile.
