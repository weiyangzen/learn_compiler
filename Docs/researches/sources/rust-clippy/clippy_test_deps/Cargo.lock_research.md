# Research: sources/rust-clippy/clippy_test_deps/Cargo.lock

## Purpose

This lockfile pins the dependency graph for the `clippy_test_deps` crate used by Clippy UI tests. It makes the test dependency set reproducible.

## Important APIs/Data Structures

The file is Cargo lockfile format version 4. It records package names, versions, registry source URLs, checksums, and dependency edges. The root package is `clippy_test_deps` version `0.1.0`, depending on `futures`, `itertools`, `libc`, `parking_lot`, `quote`, `regex`, `serde`, `syn`, and `tokio`.

## Control Flow

There is no executable control flow. Cargo consumes this file during dependency resolution and build planning to select exact crate versions and transitive dependencies.

## Dependencies

The lock includes the transitive graph for the manifest in the same crate, including packages such as `futures-*`, `tokio`, `syn`, `quote`, `serde_derive`, `regex-automata`, `parking_lot_core`, and platform support crates.

## Integration Points

It integrates with `clippy_test_deps/Cargo.toml` and the Clippy test harness by ensuring UI tests have a stable external crate environment. It is deliberately scoped to a crate outside the rustc workspace, as indicated by the manifest's standalone workspace section.

## Risks

Manual edits are discouraged by the generated-file header. Drift between `Cargo.toml` and `Cargo.lock` can break reproducibility or leave unused pins. Platform-specific dependencies in the lock may vary when regenerated with a different Cargo version or target set.

## Test/Build Signals

The main signal is `cargo` successfully resolving and building `clippy_test_deps` from the lockfile. Any dependency update should regenerate the lock and then run the test dependency build used by Clippy UI tests.
