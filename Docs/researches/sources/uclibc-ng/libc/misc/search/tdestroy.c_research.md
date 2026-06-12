# Research: sources/uclibc-ng/libc/misc/search/tdestroy.c

## Purpose

`tdestroy.c` selects the GNU tree-destruction branch from the shared tree-search implementation.

## Important APIs and Data Structures

The file defines `L_tdestroy` and includes `"_tsearch.c"`. The selected public API is `tdestroy`; the data structures and helpers are supplied by the included shared implementation.

## Control Flow

The selected branch recursively destroys left and right subtrees, invokes the caller key-free function, and frees each node.

## Dependencies

It depends on the wrapper macro contract used by `"_tsearch.c"` and on the headers included by that shared implementation.

## Integration Points

This wrapper creates a separate libc translation unit and object file for the selected symbol listed in `libc/misc/search/Makefile.in`.

## Risks

This branch is also gated inside `_tsearch.c` by `__USE_GNU`; feature macro mismatches can remove the symbol. Deep trees risk recursive stack exhaustion.

## Test/Build Signals

Build signals are successful compilation of this wrapper and a resulting object exporting `tdestroy` without also exporting unrelated branches from `"_tsearch.c"`.
