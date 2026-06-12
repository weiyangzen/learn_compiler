# Research: sources/rustfmt/tests/cargo-fmt/main.rs

## Purpose
This integration test file validates the `cargo-fmt` executable as a Cargo-facing wrapper around rustfmt. It checks command forwarding, version/help/config output, manifest-path handling, workspace/path-dependency traversal, out-of-line test module formatting, line-overflow errors, and package/crate directory-name edge cases.

## Important APIs/Data Structures
- `cargo_fmt(args)` locates the built `cargo-fmt` binary from the test executable path, adjusts `PATH` so the matching rustfmt binary is used, and returns stdout/stderr.
- `assert_that!` runs `cargo_fmt` and applies string predicates to stdout.
- CI gating uses `rustfmt_only_ci_test` to restrict tests that require built binaries and stable CI environment assumptions.

## Control Flow
Tests construct specific cargo-fmt argument arrays, run the binary, and inspect stdout or stderr for expected substrings. Manifest-path tests point at fixture crates/workspaces, while check-mode tests assert that diffs or errors mention expected canonical paths.

## Dependencies
The file uses standard environment, path, and process APIs plus `rustfmt_config_proc_macro`. It depends on the fixture Cargo projects under `tests/cargo-fmt/source` and module-resolver test crates.

## Integration Points
This is the end-to-end test layer for the cargo-fmt CLI. It connects Cargo manifests, path dependencies, workspaces, rustfmt binary resolution, and rustfmt config forwarding.

## Risks
Binary location logic must match Cargo's target directory layout. Output assertions are string-based and can fail on wording changes. Tests are sensitive to canonical path formatting, workspace membership, manifest metadata, and whether fixtures remain intentionally misformatted.

## Test/Build Signals
Passing tests show that cargo-fmt can find local rustfmt, forward arguments, traverse manifests/workspaces/path deps, and emit expected check-mode diagnostics. Failures usually appear as missing substrings in stdout/stderr or inability to launch the expected binary.
