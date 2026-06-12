# Research: sources/rustfmt/ci/Cargo.lock

## Purpose
Locks dependency resolution for the small `ci-integration` helper crate.

## Important APIs/data structures
Contains Cargo lockfile metadata with lockfile `version = 4` and a single package entry for `ci-integration` version `0.0.1`.

## Control flow
There is no executable control flow in the lockfile. Cargo reads it during locked builds to ensure the CI helper package graph is fixed.

## Dependencies
No third-party dependencies are locked here because the helper crate only uses the standard library.

## Integration points
Used by `cargo build --locked` and related commands in the `sources/rustfmt/ci` crate context.

## Risks
Because the package has no dependencies, the file is simple; the main risk is lockfile format compatibility with older Cargo versions.

## Test/build signals
`cargo build --locked` in `sources/rustfmt/ci` should accept this lockfile if Cargo supports lockfile version 4.
