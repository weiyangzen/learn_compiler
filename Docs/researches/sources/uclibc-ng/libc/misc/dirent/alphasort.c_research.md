# Research: sources/uclibc-ng/libc/misc/dirent/alphasort.c

## Purpose

`alphasort.c` implements the `alphasort` comparator used with `scandir`. It orders directory entries by locale-aware collation of `d_name` using `strcoll`, and aliases to `alphasort64` on 64-bit word-size builds.

## Important APIs/Data Structures

- Public API: `int alphasort(const struct dirent **a, const struct dirent **b)`.
- Data: reads `(*a)->d_name` and `(*b)->d_name`.
- Alias: `strong_alias_untyped(alphasort, alphasort64)` on `__WORDSIZE == 64`.

## Control Flow

The comparator receives two directory-entry pointer slots, extracts each name, and returns `strcoll`'s ordering result. On 64-bit builds the same implementation also satisfies the 64-bit entry comparator ABI.

## Dependencies

It depends on `<dirent.h>`, `<string.h>`, `and local alias helpers from dirstream.h`.

## Integration Points

It is consumed by callers of `scandir`/`scandir64` as a sorting callback and by the dirent build through `Makefile.in`.

## Risks

The comparator assumes both pointers and names are valid. Locale collation can be more expensive and less stable across locales than byte-wise comparison.

## Test/Build Signals

Tests should sort sample directory entries under C and non-C locales. Build signals include the optional `alphasort64` alias on 64-bit builds.
