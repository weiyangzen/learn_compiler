# Research: sources/make/src/w32/pathstuff.c

## Purpose

`w32/pathstuff.c` implements Windows path and path-list normalization helpers used by GNU Make.

## Important APIs and Data Structures

- `convert_vpath_to_windows32(Path, to_delim)` changes blanks to the requested delimiter, then delegates to PATH conversion.
- `convert_Path_to_windows32(Path, to_delim)` converts `:` and `;` separators in PATH-like lists while preserving drive-letter colons.
- `w32ify(filename, resolve)` returns a static buffer with backslashes converted to forward slashes and optional `_fullpath()` resolution.
- `getcwd_fs(buf, len)` calls `getcwd()` then normalizes separators through `w32ify()`.
- An unused `convert_path_to_nutc()` block preserves older NutC conversion logic.

## Control Flow

PATH conversion iterates over potential `:` or `;` separators. It treats one-character elements specially to distinguish empty buckets, drive letters, and ordinary separators, skips quoted directory contents, and rewrites real delimiters to `to_delim`. VPATH conversion first treats blanks as path delimiters. `w32ify()` optionally resolves the filename, copies it into a static buffer, and rewrites `\` to `/`.

## Dependencies

The file depends on `makeint.h`, `pathstuff.h`, C string/stdlib APIs, `_fullpath()`, `getcwd()`, and GNU Make character macros such as `ISBLANK`.

## Integration Points

`variable.c` uses `convert_Path_to_windows32()` before exporting PATH to child environments and in `sync_Path_environment()`. `vpath.c` uses `convert_vpath_to_windows32()` when parsing VPATH strings. Directory and path presentation code can use `w32ify()` and `getcwd_fs()`.

## Risks

Most conversions are in-place; immutable strings or shared buffers are unsafe. VPATH blank conversion intentionally breaks pathnames containing spaces. `w32ify()` uses one static `FILENAME_MAX` buffer, so calls overwrite previous results and are not reentrant. `_fullpath()` failure is not checked before `strncpy()` in resolve mode.

## Test and Build Signals

Signals include Windows tests for PATH with drive letters, empty path elements, mixed `:`/`;`, quoted directories, VPATH blanks, paths with spaces, resolved and unresolved `w32ify()`, and exported child `PATH` values.
