# Research: sources/uclibc-ng/libc/misc/search/lsearch.c

## Purpose

`lsearch.c` selects the find-or-append branch from the shared lsearch implementation.

## Important APIs and Data Structures

The file defines `L_lsearch` and includes `"_lsearch.c"`. The selected public API is `lsearch`; the data structures and helpers are supplied by the included shared implementation.

## Control Flow

The selected branch delegates to `lfind`; when no element matches, it appends a byte copy of the key and increments `*nmemb`.

## Dependencies

It depends on the wrapper macro contract used by `"_lsearch.c"` and on the headers included by that shared implementation.

## Integration Points

This wrapper creates a separate libc translation unit and object file for the selected symbol listed in `libc/misc/search/Makefile.in`.

## Risks

The caller must provide spare capacity in the array. The wrapper does not add any capacity checks around the shared implementation.

## Test/Build Signals

Build signals are successful compilation of this wrapper and a resulting object exporting `lsearch` without also exporting unrelated branches from `"_lsearch.c"`.
