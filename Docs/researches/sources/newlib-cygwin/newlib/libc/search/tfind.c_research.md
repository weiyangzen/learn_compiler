# Research: sources/newlib-cygwin/newlib/libc/search/tfind.c

## Purpose
Implements POSIX `tfind` lookup for the tree nodes created by `tsearch`.

## Important APIs/Data Structures
`tfind`, private `node_t`, `posix_tnode`, and comparator callback.

## Control Flow
Starting from the root pointer, it compares the search key with each node key, returns the node on equality, or follows the left/right child until a null child indicates a miss.

## Dependencies
`search.h`, `stdlib.h`, and `_SEARCH_PRIVATE` node definition.

## Integration Points
Read-only companion to `tsearch`, `tdelete`, `twalk`, and `tdestroy`.

## Risks
Comparator inconsistency can make existing keys unreachable. The function returns the node pointer, not the key pointer, matching POSIX but easy for callers to miscast.

## Test/Build Signals
Tests should cover null root pointers, misses in both subtrees, hits at root/leaf, and duplicate-key behavior after `tsearch`.
