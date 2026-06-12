# Research: sources/uclibc-ng/libc/misc/search/tsearch.c

## Purpose

`tsearch.c` selects the binary-tree find-or-insert branch from the shared tree-search implementation.

## Important APIs and Data Structures

The file defines `L_tsearch` and includes `"_tsearch.c"`. The selected public API is `tsearch`; the data structures and helpers are supplied by the included shared implementation.

## Control Flow

The selected branch searches for an equal key and, if absent, allocates and links a new node at the discovered null child pointer.

## Dependencies

It depends on the wrapper macro contract used by `"_tsearch.c"` and on the headers included by that shared implementation.

## Integration Points

This wrapper creates a separate libc translation unit and object file for the selected symbol listed in `libc/misc/search/Makefile.in`.

## Risks

Allocation failure returns null. Sorted input can produce a degenerate tree and poor search performance.

## Test/Build Signals

Build signals are successful compilation of this wrapper and a resulting object exporting `tsearch` without also exporting unrelated branches from `"_tsearch.c"`.
