# Research: sources/newlib-cygwin/newlib/libc/search/tsearch.c

## Purpose
Implements POSIX `tsearch` insertion/search for an unbalanced binary search tree.

## Important APIs/Data Structures
`tsearch`, private `node_t`, `posix_tnode`, and caller comparator.

## Control Flow
The function walks left or right according to the comparator until it finds an equal key or a null child. On a miss, it allocates a node, stores the caller key pointer, initializes child links, links it into the tree, and returns the node.

## Dependencies
`search.h`, `stdlib.h`, and `_SEARCH_PRIVATE` to expose node internals.

## Integration Points
Works with `tfind`, `tdelete`, `twalk`, and `tdestroy` over the same private node layout.

## Risks
The tree is not balanced, so ordered insertions can degrade to linear behavior and deep recursion in traversal/destroy. Keys are not copied, so caller lifetime must exceed node lifetime.

## Test/Build Signals
Tests should cover null root pointer, duplicate keys, insertion ordering, allocation failure, and compatibility with `tfind`/`twalk`.
