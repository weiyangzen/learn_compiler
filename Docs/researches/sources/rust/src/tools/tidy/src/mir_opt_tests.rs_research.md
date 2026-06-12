# Research: sources/rust/src/tools/tidy/src/mir_opt_tests.rs

## Purpose

`mir_opt_tests.rs` keeps MIR optimization tests tidy by removing stale expected-output files and banning dashes in `.rs` test filenames.

## Important APIs and Data Structures

Key functions are `check`, `check_unused_files`, and `check_dash_files`. The stale-file check uses `Vec<PathBuf>` for `.rs` tests, `HashSet<PathBuf>` for output files, `miropt_test_tools::files_for_miropt_test`, and `PanicStrategy::{Unwind, Abort}`.

## Control Flow

`check` starts diagnostics and reads the `--bless` flag. `check_unused_files` walks `tests/mir-opt`, records test sources and output files, computes all expected output paths for 32/64-bit and unwind/abort variants, removes matching expected files from the output set, then either reports or deletes leftovers. `check_dash_files` walks MIR opt sources and either reports dashed `.rs` filenames or renames them with underscores under bless.

## Dependencies

It depends on `miropt_test_tools`, `walkdir`, `crate::walk::walk_no_read`, and diagnostics. It assumes the `mir-opt` directory under the provided tests path.

## Integration Points

`main.rs` invokes this check with `tests_path`. The expected-file computation must stay aligned with compiletest/MIR-opt output naming from `miropt_test_tools`.

## Risks

Bless mode mutates the working tree by deleting stale outputs and renaming dashed tests. If `files_for_miropt_test` naming changes, this check can produce false stale-file diagnostics or delete valid outputs.

## Test and Build Signals

`x test tidy` reports stale MIR output files and dashed test names. `x test tidy --bless` is the cleanup path for stale outputs and filename normalization.
