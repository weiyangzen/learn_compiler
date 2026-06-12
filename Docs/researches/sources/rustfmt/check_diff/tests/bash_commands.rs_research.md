# Research: sources/rustfmt/check_diff/tests/bash_commands.rs

## Purpose
Tests the shell-like helper that changes the process current working directory.

## Important APIs/data structures
Uses `check_diff::change_directory_to_path`, `std::env::current_dir`, and `tempfile::Builder` to create an isolated directory.

## Control flow
`cd_test` creates a temp directory in the current working directory, calls `change_directory_to_path`, and asserts that `env::current_dir()` equals the temp path.

## Dependencies
Depends on the `check_diff` library and `tempfile`. It uses process-global current directory state.

## Integration points
Validates a helper used by `compile_rustfmt` before running git and cargo commands inside the cloned rustfmt checkout.

## Risks
Changing the process current directory in a test can interfere with concurrently running tests. The test uses a relative temp location, so the expected path depends on the process starting directory and path normalization.

## Test/build signals
This is a unit/integration test for `check_diff`; passing indicates the directory switch helper works in the current platform/test harness.
