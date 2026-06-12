# Research: sources/uclibc-ng/libc/misc/search/tdelete.c

## Purpose

`tdelete.c` selects the binary-tree deletion branch from the shared tree-search implementation.

## Important APIs and Data Structures

The file defines `L_tdelete` and includes `"_tsearch.c"`. The selected public API is `tdelete`; the data structures and helpers are supplied by the included shared implementation.

## Control Flow

The selected branch searches by comparator, removes the matched node, relinks children or successor, and frees the removed node.

## Dependencies

It depends on the wrapper macro contract used by `"_tsearch.c"` and on the headers included by that shared implementation.

## Integration Points

This wrapper creates a separate libc translation unit and object file for the selected symbol listed in `libc/misc/search/Makefile.in`.

## Risks

Deletion correctness depends on a stable comparator and caller-owned key lifetimes. The unbalanced tree can make lookup and deletion linear.

## Test/Build Signals

Build signals are successful compilation of this wrapper and a resulting object exporting `tdelete` without also exporting unrelated branches from `"_tsearch.c"`.
