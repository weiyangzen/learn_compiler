# Research: sources/newlib-cygwin/newlib/libc/search/twalk.c

## Purpose
Implements POSIX `twalk` traversal for the tree created by `tsearch`.

## Important APIs/Data Structures
`twalk`, static `trecurse`, `VISIT` values `leaf`, `preorder`, `postorder`, and `endorder`.

## Control Flow
`twalk` checks for non-null root and callback, then recursively visits a leaf once or an internal node in preorder, between-subtree postorder, and endorder positions while increasing the level value.

## Dependencies
`search.h`, `_SEARCH_PRIVATE`, and caller action callback.

## Integration Points
Traversal companion used to inspect trees built by `tsearch` and modified by `tdelete`.

## Risks
Deeply unbalanced trees can recurse deeply. Callback behavior must not corrupt the tree in ways that invalidate active recursion.

## Test/Build Signals
Tests should verify visit order and levels for empty, single-node, and multi-level trees.
