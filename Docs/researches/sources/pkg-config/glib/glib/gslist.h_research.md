# Research: sources/pkg-config/glib/glib/gslist.h

Source group: `group-007621-48a89cf4373d`
Grouped report: `Docs/researches/groups/group-007621-48a89cf4373d_research.md`

## `sources/pkg-config/glib/glib/gslist.h`
- Purpose: public declaration header for the singly linked list API.
- Exposed structure: unlike `GSequence`, `GSList` is not opaque; fields `data` and `next` are public, enabling stack-allocated or manually traversed usage.
- API surface: full CRUD, concatenation, reversal, shallow/deep copy, lookup helpers, length/index, foreach, and sorted operations.
- Convenience macro: `g_slist_next()` safely returns `next` or `NULL`.
- Dependencies: includes `gmem.h` and `gnode.h` for base GLib types and callback typedefs.
- ABI/version notes: most functions are `GLIB_AVAILABLE_IN_ALL`; `g_slist_copy_deep` is gated at `2.34`.
- Study notes: because the struct is public, ABI stability here is about field layout as much as symbol stability.
