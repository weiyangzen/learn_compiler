# Research: sources/make/gl/lib/glob.c

## Purpose
Provides GNU/glibc-derived pathname glob expansion for GNU Make on platforms without a suitable libc `glob` implementation.

## Important APIs/data structures
Exports `glob`, `globfree`, and optionally `__glob_pattern_p`.  Internal helpers include `next_brace_sub`, `glob_in_dir`, `prefix_array`, and `collated_compare`; it fills `glob_t` from `glob.in.h`.

## Control flow
Top-level `glob` validates flags, handles trailing slash and brace expansion recursively, splits directory and filename components, expands tilde forms, recursively globs directories containing metacharacters, calls `glob_in_dir` for final components, prefixes directories, optionally marks directories with slashes, and sorts results.  `glob_in_dir` scans a directory, filters entries with `fnmatch`, handles `GLOB_NOCHECK`, appends results, and honors alternate directory functions.

## Dependencies
Depends on `config.h`, system directory/stat APIs, `fnmatch.h`, `glob.h`, optional pwd/getlogin APIs, memory allocation, locale collation via `strcoll`, and platform macros such as `MK_OS_W32`, `MK_OS_DOS`, and `MK_OS_VMS`.

## Integration points
Used by GNU Make's portability layer and any code needing POSIX/GNU glob behavior when the system implementation is absent or unsuitable.

## Risks
Memory ownership of `gl_pathv` and `names` is delicate on errors.  Tilde lookup, DOS drive handling, VMS paths, and alternate directory callbacks are high-risk portability paths.  Recursive brace and directory globbing can be costly for broad patterns.

## Test/build signals
Successful compilation with generated `glob.h` and `fnmatch.h` is required.  Behavioral tests should cover braces, tilde, `GLOB_MARK`, `GLOB_DOOFFS`, no-match modes, directory-only filtering, sorting, DOS-like paths, and error callbacks.
