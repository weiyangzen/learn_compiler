# Research: sources/uclibc-ng/libc/misc/dirent/versionsort.c

## Purpose

`versionsort.c` implements the `versionsort` comparator for natural version ordering of directory entry names.

## Important APIs/Data Structures

- Public API: `int versionsort(const struct dirent **a, const struct dirent **b)`.
- Uses `strverscmp` over `d_name`.
- Aliases to `versionsort64` on 64-bit word-size builds.

## Control Flow

The comparator extracts both names and returns `strverscmp`'s version-aware ordering. On 64-bit builds it also provides the 64-bit comparator name through an alias.

## Dependencies

It depends on `<dirent.h>`, `<string.h>`, `and dirstream.h`.

## Integration Points

It is intended for use as the `compar` callback to `scandir`/`scandir64`.

## Risks

Version sorting semantics can differ from locale collation and plain lexicographic order; callers must choose the comparator intentionally. Inputs must be valid directory entries.

## Test/Build Signals

Tests should sort names such as `file2` and `file10`. Build signal includes the `versionsort64` alias on 64-bit builds.
