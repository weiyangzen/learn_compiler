# Research: sources/rust/src/tools/miri/miri-script/src/coverage.rs

## Purpose

This module provides coverage support for `./miri test --coverage`. It instruments Miri builds, collects raw LLVM profile files in a temporary directory, merges them, and prints an LLVM coverage report for Miri sources.

## Important APIs/Data Structures

- `CoverageReport { path: TempDir }` owns the temporary profile artifact directory.
- `CoverageReport::new` creates the temp directory.
- `add_env_vars(&mut MiriEnv)` appends `-C instrument-coverage` to `RUSTFLAGS` and sets `LLVM_PROFILE_FILE`.
- `show_coverage_report(&MiriEnv, features)` runs `llvm-profdata merge` and `llvm-cov report`.
- `profraw_files` enumerates collected `.profraw` files.

## Control Flow

The test command constructs `CoverageReport`, calls `add_env_vars` before building/testing, then calls `show_coverage_report` after tests. The report method finds profile files, merges them into `target/coverage.profdata`, rebuilds/locates the Miri binary, and asks `llvm-cov` to report on `src/`.

## Dependencies

The module depends on `tempfile`, `path_macro`, `xshell`, `anyhow`, `MiriEnv`, and LLVM tools from the active rustc sysroot (`llvm-profdata`, `llvm-cov`).

## Integration Points

`commands.rs` owns the coverage lifecycle during `Command::Test`. The environment variables affect all subsequent Cargo invocations performed through `MiriEnv`.

## Risks

`add_env_vars` currently reads `RUSTFLAGS` with `?`, so missing or inaccessible env state must be handled by `xshell` as expected. If tests produce no `.profraw` files, merge/report will fail. The source filter is hard-coded to `src/`, so moved source roots need updates.

## Test/Build Signals

Run `./miri test --coverage`. Expected signals are generated `.profraw` files, `target/coverage.profdata`, successful `llvm-profdata merge`, successful `llvm-cov report`, and a final "Profile data saved" line.
