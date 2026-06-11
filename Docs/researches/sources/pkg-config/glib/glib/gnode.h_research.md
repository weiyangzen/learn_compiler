# Research: sources/pkg-config/glib/glib/gnode.h

Source group: `group-007617-6465c1656f2a`
Grouped report: `Docs/researches/groups/group-007617-6465c1656f2a_research.md`

## `sources/pkg-config/glib/glib/gnode.h`
- Public declaration header for the `GNode` N-ary tree API.
- Important symbols: `GNode`, `GTraverseFlags`, `GTraverseType`, callback typedefs, `G_NODE_IS_ROOT`, `G_NODE_IS_LEAF`, insertion/access/traversal APIs, and convenience macros like `g_node_append_data`.
- Dependencies are minimal and deliberate: it includes `gmem.h`, so allocation idioms and ownership conventions align with the rest of GLib.
- Integration role: defines the stable structural layout of `struct _GNode`, so this is ABI-relevant. The implementation in `gnode.c` operates directly on this exposed struct.
- Risks: because the struct is public, callers can mutate links manually and break invariants; the safety net is only the runtime checks in API entry points. Macros like `g_node_prev_sibling` are raw field accessors.
- Study notes: the header shows the container is intrusive only in its own node links; payloads are opaque `gpointer`. Convenience macros are thin wrappers around `g_node_new` plus insertion helpers.
