# Research: sources/pkg-config/glib/glib/gbytes.h

Source group: `group-007611-f4169debe4d7`
Grouped report: `Docs/researches/groups/group-007611-f4169debe4d7_research.md`

## `sources/pkg-config/glib/glib/gbytes.h`
- Declares the public `GBytes` API for creation, slicing, refcounting, conversion back to mutable storage, and bytewise comparison/hash operations.
- Important symbols: constructors separating copy/take/static/free-func ownership models, `g_bytes_unref_to_data()`, `g_bytes_unref_to_array()`, and `g_bytes_hash`/`g_bytes_equal`/`g_bytes_compare`.
- Dependencies/config: public GLib header depending on `gtypes.h` and `garray.h`; availability annotations define ABI surface.
- Integration role: consumer-facing immutable-bytes API that complements `GByteArray`.
- Risks/study notes: callers choose ownership semantics up front; API intentionally exposes no mutation path, only conversion to copied or stolen mutable storage.
