# Research: sources/pkg-config/glib/glib/gtree.c

Source group: `group-007624-8a71378f266b`
Grouped report: `Docs/researches/groups/group-007624-8a71378f266b_research.md`

## `sources/pkg-config/glib/glib/gtree.c`
- Implements `GTree`, a balanced binary search tree with sorted traversal, lookup, insertion/replacement, removal/steal, and refcounted lifetime management.
- Important symbols/configuration: `struct _GTree`, internal `GTreeNode`, `MAX_GTREE_HEIGHT 40`, public APIs `g_tree_new*`, `g_tree_insert/replace/remove/steal/lookup/foreach/search/height/nnodes`, and core internals `g_tree_insert_internal()`, `g_tree_remove_internal()`, `g_tree_node_balance()`, `g_tree_node_rotate_left/right()`.
- Dependencies: `gtree.h` for public types, `gatomic.h` for thread-safe refcounting, `gslice.h` for node/tree allocation, and GLib assertion/return macros.
- Integration role: provides a reusable ordered map/set primitive for GLib users. The implementation is an AVL-style tree augmented with threaded predecessor/successor links via `left_child`/`right_child`, enabling efficient in-order traversal without recursion or a stack.
- Risks: correctness depends on subtle thread-link maintenance and balance propagation, especially in `g_tree_remove_internal()`; `MAX_GTREE_HEIGHT` is a fixed stack bound tied to balancing invariants; `g_tree_foreach()` documentation forbids mutation during iteration; `g_tree_destroy()` removes all entries before `unref()`, which is safe but makes destruction semantics depend on emptying first.
- Study notes: `g_tree_height()` does not recursively measure height; it derives it from AVL balances along the left spine, so it assumes the balance fields are trustworthy. Duplicate-key behavior differs between `insert` and `replace` only in which key object is retained/destroyed.
