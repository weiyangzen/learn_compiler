# Research: sources/rust/library/std/src/sys/paths/unsupported.rs

## Purpose

This file supplies unsupported fallbacks for high-level path environment APIs on platforms without filesystem or process path support.

## Important APIs/Data Structures

Important items are `getcwd`, `chdir`, uninhabited `SplitPaths`, `split_paths`, `JoinPathsError`, `join_paths`, `current_exe`, `temp_dir`, and `home_dir`.

## Control Flow

Most functions return `unsupported()` errors or panic for APIs that cannot produce a value. `join_paths` returns `Err(JoinPathsError)`, `temp_dir` panics, and `home_dir` returns `None`.

## Dependencies

The file depends on `OsStr`, `OsString`, `PhantomData`, `PathBuf`, `fmt`, `io`, and `crate::sys::pal::unsupported`.

## Integration Points

This module is selected directly for unsupported targets or mixed into partial platform implementations by `sys/paths/mod.rs`.

## Risks

The uninhabited iterator makes unsupported split paths impossible to consume safely after construction, but `split_paths` itself panics. Callers must handle unsupported errors for path environment APIs on these targets.

## Test/Build Signals

Build signals are unsupported target compilation. Tests should verify error kinds, `JoinPathsError` display text, `home_dir` returning `None`, and expected panics for `split_paths` and `temp_dir`.
