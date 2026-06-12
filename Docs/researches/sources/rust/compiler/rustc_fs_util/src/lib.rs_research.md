# Research: sources/rust/compiler/rustc_fs_util/src/lib.rs

## Purpose
This file provides shared filesystem utilities for rustc: Windows verbatim path cleanup for GCC, hard-link-or-copy file replication, path-to-C-string conversion, fallback canonicalization, and a tempdir builder with Windows retry behavior.

## Important APIs and Data Structures
`fix_windows_verbatim_for_gcc` normalizes Windows verbatim disk and UNC paths, while the non-Windows version returns the input path. `LinkOrCopy` reports whether `link_or_copy` created a hard link or copied bytes. `path_to_c_string` converts platform paths to `CString`. `try_canonicalize` returns `fs::canonicalize(path)` or falls back to `std::path::absolute`. `TempDirBuilder<'a, 'b>` wraps `tempfile::Builder` with `new`, `prefix`, `suffix`, and `tempdir_in`.

## Control Flow
`link_or_copy` first tries `fs::hard_link`. If the destination already exists, it removes it and retries the hard link. Any remaining hard-link failure falls back to `fs::copy`. `TempDirBuilder::tempdir_in` loops with exponential millisecond backoff on Windows `PermissionDenied`, then delegates directly on other platforms or after retries.

## Dependencies
The file depends on `std::ffi`, `std::fs`, `std::io`, `std::path`, platform-specific `OsStrExt` traits for Unix/WASI, and `tempfile::TempDir`.

## Integration Points
Compiler code that invokes external linkers or GCC can use the path normalization helper. Incremental compilation and artifact management can use `link_or_copy` to prefer efficient hard links while remaining portable. Consumers needing C APIs use `path_to_c_string`, and tempdir creation routes through `TempDirBuilder`.

## Risks
Windows verbatim path stripping can lose information in edge cases but works around toolchain behavior. `path_to_c_string` unwraps and will panic on interior NUL bytes or non-UTF-8 Windows paths. `link_or_copy` removes an existing destination only when the first hard-link attempt reports `AlreadyExists`, so callers must ensure that replacement is intended.

## Test/Build Signals
Platform CI is the main signal. Focused tests should cover hard-link success, fallback copy, destination replacement, `try_canonicalize` fallback for missing paths, C-string conversion failure expectations, Windows verbatim path variants, and Windows tempdir retry behavior.
