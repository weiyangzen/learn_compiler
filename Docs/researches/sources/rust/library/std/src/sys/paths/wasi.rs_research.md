# Research: sources/rust/library/std/src/sys/paths/wasi.rs

## Purpose

This file implements the subset of high-level path environment operations currently available on WASI: current directory and directory changes.

## Important APIs/Data Structures

The public functions are `getcwd`, `chdir`, and `temp_dir`.

## Control Flow

`getcwd` follows the Unix buffer-growth pattern around libc `getcwd`. `chdir` converts the path to a C string and calls libc `chdir`, returning the last OS error on failure. `temp_dir` panics because WASI does not yet support a standard temp directory here.

## Dependencies

The file depends on WASI OS string extensions, libc, `CStr`, `run_path_with_cstr`, `PathBuf`, and `io`.

## Integration Points

`sys/paths/mod.rs` selects this module for `target_os = "wasi"` and combines it with unsupported fallbacks for executable lookup, path list split/join, and home directory.

## Risks

WASI capability-based filesystem access can make process-global current-directory assumptions fragile. `temp_dir` is a panic rather than an error-returning API because `std::env::temp_dir` returns a `PathBuf`.

## Test/Build Signals

Build signals are WASI target compilation. Tests should cover current directory under configured preopens, `chdir` success and failure, and expected temp-dir panic or future implementation changes.
