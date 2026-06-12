# Research: sources/pahole/rbtree.h

## Purpose
`rbtree.h` declares the local Linux-style red-black tree API and node/root structures. It is intended as an intrusive tree primitive where callers embed `struct rb_node` inside their own records and provide their own search/compare logic.

## Important APIs/Data Structures
The key structures are `struct rb_node`, containing `rb_parent_color`, `rb_right`, and `rb_left`, and `struct rb_root`, containing the root node pointer. Macros include `container_of`, `rb_entry`, `RB_ROOT`, `RB_EMPTY_ROOT`, `RB_EMPTY_NODE`, and color/parent accessors such as `rb_parent()`, `rb_color()`, `rb_set_parent()`, and `rb_set_color()`. `rb_link_node()` initializes and links a newly placed node before balancing.

## Control Flow
The header documents the expected insertion pattern: caller searches down the tree, links a red leaf with `rb_link_node()`, then calls `rb_insert_color()` from `rbtree.c`. Search remains entirely caller-defined. Traversal and deletion are implemented in the companion C file.

## Dependencies
The header only includes `<stddef.h>` for `offsetof`. It uses GNU C `typeof` in `container_of`, so it expects a GNU-compatible compiler. The alignment attribute on `struct rb_node` supports low-bit parent/color packing.

## Integration Points
Any dwarves structure can become tree-indexed by embedding `struct rb_node`. In the listed sources, `pahole.c` embeds it in `struct structure` for sorted unique class records. The API names and semantics mirror Linux kernel rbtrees, making it familiar to kernel-adjacent code.

## Risks
Because the tree is intrusive and comparison-free at the API layer, all ordering correctness belongs to callers. The parent/color bit packing is sensitive to pointer alignment and direct writes to `rb_parent_color`. `RB_EMPTY_NODE()` only works for nodes cleared with `RB_CLEAR_NODE()`.

## Test/Build Signals
Compilation with the project’s C compiler is the primary signal, especially support for `typeof` and attributes. Runtime validation comes indirectly through callers that insert, traverse, erase, and replace nodes.
