# Research: sources/newlib-cygwin/newlib/libc/search/tdelete.c

## Purpose
Implements POSIX `tdelete` removal for the unbalanced binary tree used by `tsearch`.

## Important APIs/Data Structures
`tdelete`, private `node_t`, comparator callback, and successor replacement logic.

## Control Flow
The function searches for the matching node while retaining the parent link, handles no-left-child and right-subtree cases, finds the leftmost successor when needed, frees the removed node, relinks the parent/root, and returns the parent node pointer as specified by this implementation.

## Dependencies
`search.h`, `stdlib.h`, and `_SEARCH_PRIVATE`.

## Integration Points
Mutating companion to `tsearch`, `tfind`, `twalk`, and `tdestroy`.

## Risks
Return semantics are subtle and can be misused. Removing a node does not free caller-owned key data. As an unbalanced tree, repeated operations can become O(n).

## Test/Build Signals
Tests should remove leaves, nodes with one child, nodes with two children, root nodes, missing keys, and verify tree searchability after each deletion.
