# Research: sources/rust/src/tools/miri/test-cargo-miri/run-test.py

## Purpose
This Python runner is the top-level cargo-miri integration test driver. It runs a matrix of `cargo miri run` and `cargo miri test` commands, captures stdout and stderr, compares them with reference files, and verifies that artifacts stay under expected target directories.

## Important APIs/Data Structures
Important functions are `cargo_miri`, `normalize_stdout`, `check_output`, `test`, `test_no_rebuild`, `test_cargo_miri_run`, `test_cargo_miri_test`, and `test_cargo_miri_multi_target`. Key data comes from command-line arguments, `CARGO_EXTRA_FLAGS`, `MIRIFLAGS`, `MIRI_SYSROOT`, `CARGO_TARGET_DIR`, and reference output files.

## Control Flow
The script parses `--target`, `--bless`, and `--multi-target`, changes into the fixture directory, normalizes test environment variables, then runs run-mode and test-mode scenarios. Each scenario spawns `cargo miri`, compares outputs, and fails immediately on mismatches or unexpected rebuilds. A final loop checks that only `miri` subdirectories were created in selected target directories.

## Dependencies
Depends on Python standard modules `argparse`, `difflib`, `os`, `re`, `subprocess`, and `sys`, plus an available `cargo miri` command and the reference files in the fixture directory.

## Integration Points
This file integrates the fixture crate graph with the broader Miri test infrastructure. It checks command forwarding, target selection, custom target dirs, doctests, proc macro behavior, package selection, no-rebuild behavior, and optional multiple target handling.

## Risks
Reference output comparisons are intentionally strict, so nondeterministic time, path separators, environment variables, or parallel test output can cause false failures. The script mitigates some of this through normalization and fixed test-thread settings.

## Test/Build Signals
The script prints `TEST SUCCESSFUL!` only after all cargo-miri commands exit successfully, stdout/stderr match references, no unexpected rebuild happens, and target directories contain only expected Miri artifacts.
