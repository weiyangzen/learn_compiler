# Research: sources/rust/library/std/src/sys/path/cygwin.rs

## Purpose

This file implements syntax-level path behavior for Cygwin. It treats both slash styles as separators, reuses Windows prefix parsing, and resolves paths to absolute POSIX-style paths through Cygwin conversion APIs.

## Important APIs/Data Structures

Important exports are separator definitions, `is_verbatim_sep`, `parse_prefix`, `HAS_PREFIXES`, `absolute`, and `is_absolute`. The FFI dependency is `cygwin_conv_path` with `CCP_WIN_A_TO_POSIX`.

## Control Flow

`absolute` converts the input path to a C string, asks `cygwin_conv_path` for required size, allocates a buffer, converts the path, then normalizes components while preserving POSIX double-leading-slash semantics and trailing slash meaning. `is_absolute` treats backslash-starting paths as Windows-rooted and requires a prefix there; otherwise it uses POSIX root detection.

## Dependencies

The file depends on unix OS string byte conversion, `run_path_with_cstr`, libc Cygwin APIs, `cvt`, `Path`, `PathBuf`, and shared `windows_prefix` parsing.

## Integration Points

`sys/path/mod.rs` selects this file for `target_os = "cygwin"`. It feeds `Path::absolute`, component behavior, and prefix handling for Cygwin std path APIs.

## Risks

Correctness depends on Cygwin's path conversion semantics and UTF-8/null-terminated input. Cygwin's treatment of `/` in Windows-like verbatim paths differs from Windows, so shared prefix parsing has target-specific branches.

## Test/Build Signals

Build signals are Cygwin target compilation and availability of `cygwin_conv_path`. Tests should cover POSIX paths, Win32 paths, UNC/verbatim prefixes, double slashes, trailing slashes, relative paths, and embedded-NUL rejection through C string conversion.
