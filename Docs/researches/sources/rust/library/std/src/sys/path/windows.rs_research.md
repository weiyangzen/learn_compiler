# Research: sources/rust/library/std/src/sys/path/windows.rs

## Purpose

This file implements Windows path syntax support, native UTF-16 path conversion, long-path verbatim prefixing, and absolute-path checks for std.

## Important APIs/Data Structures

Important items are `WCStr`, `with_native_path`, `is_verbatim_sep`, `is_verbatim`, `is_file_name`, `has_trailing_slash`, `append_suffix`, `maybe_verbatim`, `get_long_path`, `absolute`, `is_absolute`, and `is_absolute_exact`. It re-exports `parse_prefix` from `windows_prefix`.

## Control Flow

`maybe_verbatim` converts a path to null-terminated UTF-16 and passes it to `get_long_path`. `get_long_path` returns already-verbatim, empty, or short absolute paths early; otherwise it calls `GetFullPathNameW`, then conditionally prepends `\\?\`, `\\?\UNC\`, or adjusted device prefixes. `absolute` preserves verbatim paths and otherwise calls `GetFullPathNameW`.

## Dependencies

The file depends on Windows PAL UTF-16 helpers, Windows C APIs, `utf16!`, `OsStr`/`OsString`, `Path`/`PathBuf`, and the sibling `windows_prefix` parser.

## Integration Points

This is selected for Windows by `sys/path/mod.rs`. File, directory, and process APIs use `with_native_path` and `maybe_verbatim` when passing paths to WinAPI.

## Risks

Long-path normalization must avoid changing user-visible semantics except when needed. Verbatim paths reject NULs but otherwise avoid normalization. Device names, UNC paths, short-drive paths, and MAX_PATH edge cases are sensitive to Windows API behavior.

## Test/Build Signals

Tests should cover long path prefixing, UNC conversion, device namespace conversion, short absolute early returns, embedded NUL errors, verbatim preservation, `absolute`, and `is_absolute_exact`.
