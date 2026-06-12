# Research: sources/uclibc-ng/libc/misc/dirent/readdir64.c

## Purpose

`readdir64.c` provides the `readdir64` large-file variant on non-64-bit word-size builds by including `readdir.c` with 64-bit type and getdents macros.

## Important APIs/Data Structures

- Selector macros when active: `__READDIR readdir64`, `__DIRENT_TYPE struct dirent64`, `and __GETDENTS __getdents64`.
- Gated by `<_lfs_64.h>` and `__WORDSIZE != 64`.

## Control Flow

On non-64-bit builds it includes the shared `readdir.c` body with 64-bit record types. On 64-bit builds no body is emitted because `readdir.c` aliases the base function to `readdir64`.

## Dependencies

It depends on LFS support, `<dirent.h>`, and the shared `readdir.c` implementation.

## Integration Points

It integrates large-file directory iteration without duplicating the buffer-walking logic.

## Risks

Duplicate or missing aliases can occur if word-size gates diverge from `readdir.c`. Runtime risks match `readdir`: returned records point into the stream buffer.

## Test/Build Signals

Build on 32-bit should produce a real `readdir64`; build on 64-bit should rely on aliasing. Functional tests should enumerate large inode/off_t capable directories.
