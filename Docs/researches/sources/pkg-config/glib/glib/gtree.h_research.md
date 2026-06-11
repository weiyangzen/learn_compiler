# Research: sources/pkg-config/glib/glib/gtree.h

Source group: `group-007624-8a71378f266b`
Grouped report: `Docs/researches/groups/group-007624-8a71378f266b_research.md`

## `sources/pkg-config/glib/glib/gtree.h`
- Public header for the balanced-tree API.
- Important symbols: opaque `GTree`, callback typedef `GTraverseFunc`, constructors with optional compare data and destroy hooks, ref/unref, mutation/query APIs, deprecated `g_tree_traverse()`, and metadata queries `g_tree_height()`/`g_tree_nnodes()`.
- Dependencies: `<glib/gnode.h>` for `GTraverseType` and base GLib types/macros.
- Integration role: defines the container contract: caller-supplied ordering via `GCompareFunc`/`GCompareDataFunc`, optional ownership via destroy notifiers, and traversal/search hooks.
- Risks/study notes: the header does not expose any iterator object; traversal is callback-based only, and mutation rules are documented rather than enforced. `g_tree_traverse()` is deprecated because structural traversal order is less meaningful than sorted-order iteration.
