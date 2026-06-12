# Research: sources/rust/src/tools/clippy/clippy_test_deps/Cargo.lock

## Purpose
This lockfile pins the dependency graph for the `clippy_test_deps` helper crate, making third-party crates available to Clippy UI tests with reproducible versions.

## Important APIs/Data Structures
The file is Cargo lockfile format version 4. It lists package entries with names, versions, registry sources, checksums, and dependency arrays. The local `clippy_test_deps` package depends on `futures`, `itertools`, `libc`, `parking_lot`, `quote`, `regex`, `serde`, `syn`, and `tokio`.

## Control Flow
There is no executable control flow. Cargo consumes the lockfile during dependency resolution and build planning.

## Dependencies
The lockfile is generated from `clippy_test_deps/Cargo.toml`. It pulls crates from the crates.io index, including transitive crates such as `aho-corasick`, `bytes`, `futures-*`, and platform-specific support crates.

## Integration Points
The helper crate is deliberately separate from the rustc workspace, so UI tests can rely on external crates without altering the main workspace dependency graph.

## Risks
Manual edits are fragile and can desynchronize checksums or transitive dependency versions. Updating `Cargo.toml` without refreshing the lockfile can break reproducibility or test builds.

## Test/Build Signals
`cargo` resolution and Clippy test setup are the main signals. A clean build of `clippy_test_deps` confirms the lockfile remains consistent with the manifest.
