# Research: sources/valgrind/coregrind/m_pathscan.c

## Purpose

`m_pathscan.c` resolves executable names against `PATH` and extracts script interpreter paths from shebang files. It supplies the core path-scanning behavior used when Valgrind needs to locate a client executable or understand an interpreter script.

## Important APIs/data structures

- `scan_colsep` scans a mutable colon-separated string by temporarily replacing separators with NUL bytes and invoking a callback for each entry.
- Static globals `executable_name_in` and `executable_name_out` pass state into `match_executable`.
- `match_executable` builds `entry/executable`, rejects directories, prefers readable/executable matches, and remembers the first readable non-executable candidate.
- `VG_(find_executable)` returns the input unchanged if it contains `/`, otherwise searches `PATH` and returns a Valgrind-allocated path or `NULL`.
- `VG_(try_get_interp)` reads the beginning of a file and extracts the interpreter token after `#!`.

## Control flow

For executable search, `VG_(find_executable)` checks for a slash first. Paths containing slash are not validated in this file, preserving better downstream diagnostics. For plain names, it fetches `PATH`, clears any previous static output, sets static input state, and calls `scan_colsep`. Each path element is treated as `.` when empty. Search stops immediately on a readable executable; otherwise a readable non-executable is kept only as a fallback while later entries are checked.

For interpreter detection, `VG_(try_get_interp)` opens the candidate executable read-only, preads up to 4096 bytes, closes the descriptor, verifies a `#!` prefix, skips spaces/tabs after it, scans until whitespace, ensures the output buffer is large enough, copies the interpreter path, and NUL-terminates it.

## Dependencies

The module depends on core libc string/memory helpers, assertions, file wrappers (`VG_(open)`, `VG_(pread)`, `VG_(close)`, `VG_(access)`, `VG_(is_dir)`), process environment access, core printing, and malloc/free wrappers for returned executable paths.

## Integration points

- Client startup code can call `VG_(find_executable)` before exec loading.
- Script handling can call `VG_(try_get_interp)` to identify an interpreter path for `#!` scripts.
- Returned `executable_name_out` storage is owned by this module between calls; it is freed/replaced on the next `VG_(find_executable)` search.

## Risks

- `scan_colsep` mutates the `PATH` string temporarily; it assumes the environment string returned by `VG_(getenv)` is mutable or at least safe in Valgrind's environment model.
- `VG_(find_executable)` returns a pointer to static module state for path search results, so callers should not expect it to survive later searches.
- A readable but non-executable earlier match can be returned if no executable match exists.
- `try_get_interp` only inspects the first 4096 bytes and stops interpreter parsing at any whitespace, so interpreter arguments after the path are intentionally ignored.
- Interpreter extraction fails when the interpreter path length is greater than or equal to the supplied output buffer length.

## Test/build signals

Tests should cover slash-containing names, empty and unset `PATH`, empty path components mapping to `.`, directory rejection, executable preference over readable-only fallback, static output replacement across repeated calls, shebang parsing with spaces/tabs, non-shebang files, short read/open failures, and too-small interpreter buffers.
