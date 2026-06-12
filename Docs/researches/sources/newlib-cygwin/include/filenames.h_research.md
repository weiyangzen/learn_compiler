# Research: sources/newlib-cygwin/include/filenames.h

## Purpose
Defines portable filename interpretation helpers for POSIX, DOS-like, Cygwin, OS/2, Windows, and Apple case-insensitive environments. It centralizes path separator, drive prefix, absolute path, comparison, equality, and hashing behavior.

## Important APIs/Data Structures
Macros include `HAVE_DOS_BASED_FILE_SYSTEM`, `HAVE_CASE_INSENSITIVE_FILE_SYSTEM`, `HAS_DRIVE_SPEC`, `IS_DIR_SEPARATOR`, `IS_ABSOLUTE_PATH`, `STRIP_DRIVE_SPEC`, DOS/Unix-specific variants, and helper macros parameterized by DOS behavior. Functions include `filename_cmp`, `filename_ncmp`, `filename_hash`, `filename_eq`, and `canonical_filename_eq`.

## Control Flow
Compile-time platform conditionals choose DOS-like vs Unix-like semantics. Runtime consumers call comparison/hash helpers to normalize lookup behavior in hash tables and path handling.

## Dependencies
Includes `hashtab.h` for `hashval_t` and exposes C linkage for C++.

## Integration Points
Used by BFD/libiberty-style file lookup, archive/member handling, dependency caches, and hash tables keyed by filenames.

## Risks
Path semantics are platform-sensitive. `d:foo` is treated as absolute for the “should prepend cwd” use case, although it is only semi-absolute on DOS-like systems. Case-insensitive behavior must match the host filesystem assumptions.

## Test/Build Signals
Signals include host-specific build coverage, comparison/hash tests for slash vs backslash, drive prefixes, Apple case-folding, Cygwin behavior, and hash-table lookup consistency.
