# Research: sources/pkg-config/glib/glib/gnode.c

Source group: `group-007617-6465c1656f2a`
Grouped report: `Docs/researches/groups/group-007617-6465c1656f2a_research.md`

## `sources/pkg-config/glib/glib/gnode.c`
- Implements GLib’s mutable N-ary tree container `GNode`: allocation, insertion/unlinking, copy/deep-copy, traversal, search, sibling/child accessors, and structural queries.
- Important symbols: `g_node_new/destroy/unlink`, `g_node_insert*`, `g_node_copy{,_deep}`, `g_node_traverse`, `g_node_find`, `g_node_n_nodes`, `g_node_reverse_children`, and the internal traversal helpers for pre/post/in/level order.
- Dependencies are small: slice allocation for node storage and `g_return_*`/test macros for contract checks. Data payload ownership is external except when caller supplies a `GCopyFunc` to deep-copy.
- Integration role: this is a general-purpose container implementation sitting above `gmem`/`gslice`. Public APIs in `gnode.h` mostly forward directly into these list-manipulating primitives.
- Risks: tree integrity assumes callers only insert root nodes (`G_NODE_IS_ROOT(node)` precondition). Traversal is recursive, so very deep trees can hit stack limits. “In-order” traversal is defined for N-ary trees by visiting first child, node, then remaining children, which may surprise consumers expecting binary-tree semantics.
- Study notes: children are stored as a doubly linked sibling list from `node->children`. Many operations are O(number of siblings) or fully recursive; there is no cached child count or height.
