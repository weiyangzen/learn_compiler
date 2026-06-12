# Research: sources/rust-bindgen/Cargo.lock

## Purpose
Pins the exact dependency graph for the rust-bindgen workspace so CI, tests, and release builds resolve reproducibly.

## Important APIs/Data Structures
Cargo lockfile version is `3`; it contains 86 package entries. Workspace packages visible in the lock include `bindgen`, `bindgen-cli`, `bindgen-integration`, `bindgen-tests`, `tests_expectations`.

## Control Flow
Cargo reads this file after manifest resolution, selects exact crate versions and checksums, and updates it when dependencies or features change.

## Dependencies
Depends on the package manifests in the workspace and the crates.io index checksums recorded for registry dependencies.

## Integration Points
Used by GitHub Actions, AppVeyor, local cargo commands, cargo-release, and cargo-dist to keep dependency selection stable.

## Risks
Manual edits are unsafe because checksums and transitive versions must match Cargo resolution. Dependency updates can alter generated output, MSRV compatibility, or libclang behavior indirectly.

## Test/Build Signals
`cargo check --locked`, `cargo test --locked`, and CI jobs validate that the lockfile is current and sufficient for workspace builds.
