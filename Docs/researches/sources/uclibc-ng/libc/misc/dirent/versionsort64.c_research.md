# Research: sources/uclibc-ng/libc/misc/dirent/versionsort64.c

## Purpose

`versionsort64.c` supplies `versionsort64` on non-64-bit word-size builds. Native 64-bit builds receive the symbol from `versionsort.c` aliasing.

## Important APIs/Data Structures

- Public API when active: `int versionsort64(const struct dirent64 **a, const struct dirent64 **b)`.
- Uses `strverscmp` over `d_name`.
- Gated by `<_lfs_64.h>` and `__WORDSIZE != 64`.

## Control Flow

For non-64-bit builds it compares two `struct dirent64` names with `strverscmp`. For 64-bit builds the function body is excluded.

## Dependencies

It depends on LFS headers, `<dirent.h>`, `<string.h>`, `and dirstream.h` when active.

## Integration Points

It integrates `scandir64` with natural version ordering callbacks.

## Risks

The body/alias split must remain synchronized with the base comparator. Runtime semantics match `versionsort`.

## Test/Build Signals

Build on 32-bit should emit a real symbol; 64-bit builds should not duplicate it. Functional tests mirror `versionsort` with `dirent64` records.
