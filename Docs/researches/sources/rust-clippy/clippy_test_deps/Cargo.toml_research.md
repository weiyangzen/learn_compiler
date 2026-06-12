# Research: sources/rust-clippy/clippy_test_deps/Cargo.toml

## Purpose

This manifest defines a small helper crate that makes common third-party dependencies available to Clippy UI tests.

## Important APIs/Data Structures

The `[package]` section names the crate `clippy_test_deps`, version `0.1.0`, edition `2021`. The `[dependencies]` section lists test-facing crates: `libc`, `regex`, `serde` with `derive`, `quote`, `syn` with `full`, `futures`, `parking_lot`, `tokio` with `io-util`, and `itertools`. An empty `[workspace]` keeps this crate outside the rustc workspace.

## Control Flow

There is no runtime control flow in the manifest. Cargo reads it to resolve, build, and expose dependencies.

## Dependencies

All dependencies are external crates used for tests rather than production Clippy code. The lockfile pins their exact versions and transitive dependencies.

## Integration Points

The crate integrates with UI tests that need external crates available. The standalone workspace marker prevents it from inheriting rustc workspace settings.

## Risks

Adding dependencies increases UI test build time and lockfile churn. Feature choices matter: too few features can make tests fail to compile, while too many can mask missing-feature issues. Edition changes affect test code parsing.

## Test/Build Signals

`cargo build` or the Clippy test harness building this crate is the main signal. Dependency changes should be reflected in `Cargo.lock` and validated by affected UI tests.
