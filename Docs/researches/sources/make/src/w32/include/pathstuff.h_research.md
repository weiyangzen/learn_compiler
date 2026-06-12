# Research: sources/make/src/w32/include/pathstuff.h

## Purpose

`w32/include/pathstuff.h` declares Windows pathname conversion helpers used by make's variable, VPATH, and directory code.

## Important APIs and Data Structures

- `convert_Path_to_windows32(char *Path, char to_delim)` canonicalizes PATH-like delimiter-separated strings in place.
- `convert_vpath_to_windows32(char *Path, char to_delim)` adapts VPATH-like strings, including blank-to-delimiter conversion.
- `w32ify(const char *file, int resolve)` returns a slash-normalized Windows path.
- `getcwd_fs(char *buf, int len)` gets the current directory and normalizes separators.

## Control Flow

The header only declares functions. Runtime behavior is provided by `w32/pathstuff.c`.

## Dependencies

No external dependencies are included here. Callers depend on the implementation's use of GNU Make path macros and Windows/C runtime path functions.

## Integration Points

`variable.c` uses `convert_Path_to_windows32()` for exported `PATH` and environment synchronization. `vpath.c` uses `convert_vpath_to_windows32()` when parsing VPATH on Windows. Other Windows path code can use `w32ify()` and `getcwd_fs()`.

## Risks

All conversion APIs return mutable buffers and some operate in place, so callers must pass writable strings and account for static-buffer reuse in `w32ify()`. Delimiter conversion can alter paths containing spaces.

## Test and Build Signals

Signals include Windows VPATH parsing tests, PATH export tests, current-directory normalization tests, drive-letter delimiter handling, and builds that include this header from both core and Windows-specific sources.
