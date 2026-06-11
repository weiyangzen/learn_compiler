# Research: sources/pkg-config/glib/glib/garray.c

Source group: `group-007610-6a80f046e071`
Grouped report: `Docs/researches/groups/group-007610-6a80f046e071_research.md`

## `sources/pkg-config/glib/glib/garray.c`
- Purpose: implementation of three resizable container families: `GArray` (typed byte buffer), `GPtrArray` (pointer vector), and `GByteArray` (byte-specialized `GArray`).
- Important symbols: internal `GRealArray` and `GRealPtrArray` add allocation size, element size, refcount, and destroy hooks beyond public headers; growth handled by `g_array_maybe_expand()` / `g_ptr_array_maybe_expand()` using `g_nearest_pow()` and `MIN_ARRAY_SIZE`; free paths centralized in `array_free()` / `ptr_array_free()`.
- Dependencies: memory/thread helpers (`g_slice_*`, `g_realloc`, atomic refcount ops), sorting via `g_qsort_with_data`, `GBytes` conversion, `g_mem_gc_friendly`, `g_memmove`, assertions/macros from other GLib headers.
- Integration role: core mutable sequence implementation reused directly by public array APIs and indirectly by other GLib subsystems; `GByteArray` is thin wrapper over `GArray`.
- Risks: removal APIs with destroy hooks can return pointers that the free function may already have destroyed (`g_ptr_array_remove_index*`); wrapper-preserving `free` behavior when refcount > 1 is subtle; expansion uses power-of-two bytes and could overflow silently only insofar as `guint` arithmetic permits; raw `memcpy/memmove` assume trivially movable elements unless caller provides cleanup only.
- Study notes: `zero_terminated` adds an extra zeroed element slot, not a semantic length change; `clear_func` on `GArray` clears element contents but must not free the element storage itself; stable sort guarantee is implemented by avoiding libc `qsort`.
