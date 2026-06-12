# Research: sources/rust-clippy/tests/versioncheck.rs

## Purpose
Rust unit tests that enforce version consistency between Clippy crates and the rustc toolchain used to build them.

## Important APIs/Data Structures
Defines tests `consistent_clippy_crate_versions`, `check_that_clippy_has_the_same_major_version_as_rustc`, and `check_host_compiler`; helper `read_version` parses `Cargo.toml` files; uses `rustc_tools_util::get_version_info!` and `std::process::Command`.

## Control Flow
Each test exits early when `RUSTC_TEST_SUITE` is set. The first compares package versions across Clippy crates, the second parses `rustc --version`, and the third asserts a nightly host compiler.

## Dependencies
Depends on filesystem reads, current working directory at the Clippy crate root, `RUSTC_REAL` fallback behavior, and rustc-tools-util metadata.

## Integration Points
Runs as part of Clippy tests outside the upstream rustc test suite to keep crate metadata aligned with the compiler release train.

## Risks
Parsing assumes `version = ...` layout and rustc version string shape; running from the wrong directory or inside rust-lang/rust would make checks inappropriate.

## Test/Build Signals
`cargo test -p clippy` style test runs should pass unless crate versions or toolchain channel drift.
