# Research: sources/uclibc-ng/libc/misc/search/tfind.c

## Purpose

`tfind.c` selects the binary-tree lookup branch from the shared tree-search implementation.

## Important APIs and Data Structures

The file defines `L_tfind` and includes `"_tsearch.c"`. The selected public API is `tfind`; the data structures and helpers are supplied by the included shared implementation.

## Control Flow

The selected branch descends left or right according to the comparator until it finds an equal key or a null child.

## Dependencies

It depends on the wrapper macro contract used by `"_tsearch.c"` and on the headers included by that shared implementation.

## Integration Points

This wrapper creates a separate libc translation unit and object file for the selected symbol listed in `libc/misc/search/Makefile.in`.

## Risks

Lookup performance is linear in the worst case because the tree is not balanced. Comparator instability can make stored keys unreachable.

## Test/Build Signals

Build signals are successful compilation of this wrapper and a resulting object exporting `tfind` without also exporting unrelated branches from `"_tsearch.c"`.
