# Research: sources/uclibc-ng/libc/misc/search/hcreate_r.c

## Purpose

`hcreate_r.c` selects the reentrant hash-table creation branch from the shared hash-search implementation.

## Important APIs and Data Structures

The file defines `L_hcreate_r` and includes `"_hsearch_r.c"`. The selected public API is `hcreate_r`; the data structures and helpers are supplied by the included shared implementation.

## Control Flow

The preprocessor enables only the `hcreate_r` branch. At runtime that branch validates the table descriptor, picks a prime table size, initializes counters, and allocates the table.

## Dependencies

It depends on the wrapper macro contract used by `"_hsearch_r.c"` and on the headers included by that shared implementation.

## Integration Points

This wrapper creates a separate libc translation unit and object file for the selected symbol listed in `libc/misc/search/Makefile.in`.

## Risks

The wrapper itself is small, so risks are build-configuration risks: a wrong macro or include path would silently select the wrong implementation branch or no branch.

## Test/Build Signals

Build signals are successful compilation of this wrapper and a resulting object exporting `hcreate_r` without also exporting unrelated branches from `"_hsearch_r.c"`.
