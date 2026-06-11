# Research: sources/pkg-config/glib/glib/gbytes.c

Source group: `group-007611-f4169debe4d7`
Grouped report: `Docs/researches/groups/group-007611-f4169debe4d7_research.md`

## `sources/pkg-config/glib/glib/gbytes.c`
- Implements `GBytes`, an immutable refcounted byte-sequence object that can own memory from multiple allocators through a stored destructor callback.
- Important symbols: `_GBytes` fields (`data`, `size`, `ref_count`, `free_func`, `user_data`), constructors (`g_bytes_new*`), reference ops, equality/hash/compare helpers, and stealing optimization via `try_steal_and_unref()`.
- Dependencies/config: uses `gatomic.h` for thread-safe refcounting, `garray.h` for `GByteArray` conversion, `gslice.h` for object allocation, and common GLib memory/message helpers.
- Integration role: common immutable binary blob type that can be shared safely across subsystems, used as hash/table/tree keys and as a handoff format between mutable and immutable byte containers.
- Risks/study notes: zero-copy transfer in `g_bytes_unref_to_data()`/`_to_array()` only works when the last reference owns `g_free`-compatible storage; `g_bytes_new_from_bytes()` creates slices by holding a ref on the parent `GBytes`; equality/compare use raw `memcmp`, so semantics are purely bytewise.
