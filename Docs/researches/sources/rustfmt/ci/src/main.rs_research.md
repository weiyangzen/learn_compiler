# Research: sources/rustfmt/ci/src/main.rs

## Purpose
Provides the top-level entry point for the rustfmt CI helper executable.

## Important APIs/data structures
Declares modules `build_and_test`, `common`, and `integration`. Uses command-line arguments directly via `std::env::args()`.

## Control flow
`main` skips the binary name, matches the first argument, dispatches to `integration::runner` or `build_and_test::runner`, prints any returned error to stderr, and exits with status 1 on failure.

## Dependencies
Depends only on sibling modules and the standard library.

## Integration points
This file is the dispatcher for the `ci-integration` crate defined by `ci/Cargo.toml`.

## Risks
The command interface is intentionally minimal and has no help output beyond error strings. Unknown or missing modes fail immediately.

## Test/build signals
Compilation validates module wiring. Functional signals come from running `ci-integration build-and-test` or `ci-integration integration <repo>`.
