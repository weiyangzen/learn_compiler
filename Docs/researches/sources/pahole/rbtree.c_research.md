# Research: sources/pahole/rbtree.c

## Purpose
`rbtree.c` provides the red-black tree implementation used by the pahole/dwarves codebase for ordered in-memory indexes. In this work item, `pahole.c` uses the API to keep unique/sorted `struct structure` records.

## Important APIs/Data Structures
The implementation operates on `struct rb_node` and `struct rb_root` from `rbtree.h`. Public functions are `rb_insert_color()`, `rb_erase()`, `rb_first()`, `rb_last()`, `rb_next()`, `rb_prev()`, and `rb_replace_node()`. Internal helpers `__rb_rotate_left()`, `__rb_rotate_right()`, and `__rb_erase_color()` maintain tree balance and color invariants.

## Control Flow
Users first perform their own binary-search insertion and call `rb_link_node()` from the header, then call `rb_insert_color()` to rebalance. Deletion via `rb_erase()` handles zero/one-child cases directly and two-child cases by replacing the node with its in-order successor, then calls `__rb_erase_color()` if a black node was removed. Traversal helpers walk to leftmost/rightmost nodes or climb parent links to find successors and predecessors.

## Dependencies
The only direct include is `rbtree.h`. The implementation is a local copy of Linux-style rbtree code and depends on parent/color bit packing macros supplied by the header.

## Integration Points
The API is callback-free; callers define comparison/search behavior themselves. In `pahole.c`, structures are inserted by class/type comparisons and traversed using `rb_first()`/`rb_next()` for sorted output and cleanup. This makes the tree a low-level performance primitive rather than a policy layer.

## Risks
The code assumes valid tree invariants and non-NULL sibling nodes in erase fixup paths; misuse by callers can crash. Parent pointer and color share low bits of `rb_parent_color`, so `struct rb_node` alignment is required. Replacement with `rb_replace_node()` copies the victim node wholesale and does not rebalance, so it is only safe when the replacement preserves ordering.

## Test/Build Signals
There is no standalone test in this listed set. Indirect signals are successful sorted/deduplicated `pahole --sort` output and any code path that inserts and erases structure records without corrupting traversal.
