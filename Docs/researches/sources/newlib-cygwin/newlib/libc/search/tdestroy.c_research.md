# Research: sources/newlib-cygwin/newlib/libc/search/tdestroy.c

## Purpose
Implements GNU-style `tdestroy` for freeing every node in a search tree.

## Important APIs/Data Structures
`tdestroy`, static `trecurse`, private `node_t`, and caller `freefct` for key payloads.

## Control Flow
The recursive helper postorder-traverses left and right children, calls `freefct` on each node key, then frees the node itself. `tdestroy` starts recursion only when the root is non-null.

## Dependencies
`search.h`, `stdlib.h`, and `_SEARCH_PRIVATE`.

## Integration Points
Completes the lifecycle for trees built by `tsearch`; it frees node storage and delegates key storage cleanup to the caller.

## Risks
Passing a null `freefct` would dereference a null callback. Deep unbalanced trees can overflow stack during recursive destruction.

## Test/Build Signals
Tests should destroy empty, single-node, and skewed trees while verifying key cleanup callback counts and memory release.
