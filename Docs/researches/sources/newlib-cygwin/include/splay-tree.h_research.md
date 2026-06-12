# Research: sources/newlib-cygwin/include/splay-tree.h

## Purpose
Declares GCC's generic splay-tree container, providing amortized logarithmic lookup, insert, remove, predecessor/successor, min/max, and traversal operations over integer-sized keys and values.

## Important APIs/Data Structures
`splay_tree_key` and `splay_tree_value` are `uintptr_t`. `struct splay_tree_node_s` exposes key, value, and child pointers. `struct splay_tree_s` stores root, comparison, deletion hooks, allocator hooks, and allocation data. Creation APIs include default and allocator-aware constructors.

## Control Flow
Clients create a tree with comparison and optional destructor hooks, insert or look up keys, traverse with `splay_tree_foreach`, and delete the tree. Lookups and modifications splay accessed nodes toward the root in the implementation.

## Dependencies
Includes `ansidecl.h` and integer-width headers when available. It relies on an implementation object for all exported functions.

## Integration Points
Used throughout compiler infrastructure for maps keyed by pointers, integers, symbols, or offsets. Built-in comparators support integer and pointer keys.

## Risks
Keys and values are integer casts, so callers must preserve pointer-width safety. Traversal mutation rules are implementation-sensitive. Custom allocators must obey allocation and deallocation callback contracts.

## Test/Build Signals
Unit tests should validate insertion replacement, removal hooks, ordering, predecessor/successor edges, custom allocators, and pointer-size builds.
