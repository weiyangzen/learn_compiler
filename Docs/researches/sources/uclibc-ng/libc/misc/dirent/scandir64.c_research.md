# Research: sources/uclibc-ng/libc/misc/dirent/scandir64.c

## Purpose

`scandir64.c` provides `scandir64` on non-64-bit word-size builds by including `scandir.c` with large-file directory entry types.

## Important APIs/Data Structures

- Selector macros: `__SCANDIR scandir64`, `__DIRENT_TYPE struct dirent64`, `and __READDIR readdir64`.
- Gated by `<_lfs_64.h>` and `__WORDSIZE != 64`.

## Control Flow

When active, it compiles the shared `scandir.c` algorithm against `struct dirent64` and `readdir64`. On 64-bit builds the base `scandir.c` alias covers `scandir64`.

## Dependencies

It depends on large-file support, `<dirent.h>`, and the shared scandir implementation.

## Integration Points

It integrates large-file directory enumeration with selector and comparator callbacks for `struct dirent64`.

## Risks

The word-size gate must align with `scandir.c` aliasing. Runtime ownership and allocation risks are the same as `scandir`.

## Test/Build Signals

Build should expose `scandir64` exactly once. Functional tests should filter and sort `struct dirent64` results.
