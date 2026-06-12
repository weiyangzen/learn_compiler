# Research: sources/uclibc-ng/libc/misc/search/hdestroy_r.c

## Purpose

`hdestroy_r.c` selects the reentrant hash-table destruction branch from the shared hash-search implementation.

## Important APIs and Data Structures

The file defines `L_hdestroy_r` and includes `"_hsearch_r.c"`. The selected public API is `hdestroy_r`; the data structures and helpers are supplied by the included shared implementation.

## Control Flow

The preprocessor enables only the `hdestroy_r` branch. At runtime the selected function validates the descriptor, frees the allocated table, and clears the table pointer.

## Dependencies

It depends on the wrapper macro contract used by `"_hsearch_r.c"` and on the headers included by that shared implementation.

## Integration Points

This wrapper creates a separate libc translation unit and object file for the selected symbol listed in `libc/misc/search/Makefile.in`.

## Risks

Callers must not use entries after destruction. The wrapper risk is an incorrect `L_*` macro causing the wrong object contents.

## Test/Build Signals

Build signals are successful compilation of this wrapper and a resulting object exporting `hdestroy_r` without also exporting unrelated branches from `"_hsearch_r.c"`.
