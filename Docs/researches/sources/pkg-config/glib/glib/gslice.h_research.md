# Research: sources/pkg-config/glib/glib/gslice.h

Source group: `group-007621-48a89cf4373d`
Grouped report: `Docs/researches/groups/group-007621-48a89cf4373d_research.md`

## `sources/pkg-config/glib/glib/gslice.h`
- Purpose: public slice allocator API and convenience macros.
- Core API: `g_slice_alloc`, `g_slice_alloc0`, `g_slice_copy`, `g_slice_free1`, `g_slice_free_chain_with_offset`.
- Important macros: `g_slice_new`, `g_slice_new0`, `g_slice_dup`, `g_slice_free`, `g_slice_free_chain`. They encode type-safe size calculation and in some cases compile-time pointer-type checking tricks.
- Debug/config surface: deprecated `GSliceConfig` enum and getters/setters remain declared; `g_slice_debug_tree_statistics()` is available only under `G_ENABLE_DEBUG`.
- ABI/header discipline: guarded for inclusion via `<glib.h>` and annotated with allocation attributes like `G_GNUC_ALLOC_SIZE`.
- Integration role: many GLib containers use this header to allocate fixed-size nodes without depending on allocator internals.
- Study notes: the macros are part of the ergonomics story; the actual allocator contract still requires size consistency between alloc and free.
