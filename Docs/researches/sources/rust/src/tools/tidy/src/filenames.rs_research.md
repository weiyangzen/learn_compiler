# Research: sources/rust/src/tools/tidy/src/filenames.rs

## Purpose

`filenames.rs` enforces repository filename portability. It rejects tracked paths that are non-UTF-8, contain control characters, or contain `:`, which is problematic for Windows compatibility.

## Important APIs and Data Structures

The public API is `check(root_path, tidy_ctx)`. It shells out to `git -C <root> ls-files -z`, splits stdout on NUL bytes, and validates each byte sequence through `str::from_utf8` and character checks.

## Control Flow

`check` starts a `filenames` diagnostic, obtains the committed file list from Git, iterates every NUL-delimited filename, and emits tidy errors for invalid UTF-8, control characters, or colon-containing names. Untracked local files are deliberately ignored.

## Dependencies

The module depends on `std::process::Command`, `std::path::Path`, and `crate::diagnostics::TidyCtx`. It requires Git and a repository checkout with `ls-files` support.

## Integration Points

`main.rs` runs this check near the end of tidy, after `triagebot` and before the feature/unstable-book sequence. The check applies to the whole repository root rather than a source subdirectory.

## Risks

The code unwraps command execution, so missing Git or unusual repository state can panic instead of reporting a tidy error. It validates only tracked paths, so generated or temporary invalid names are intentionally outside its scope.

## Test and Build Signals

The primary signal is `x test tidy` in a Git checkout. A failing check reports the offending path text, using lossy UTF-8 for non-UTF-8 names.
