# Research: sources/pkg-config/glib/glib/gmem.h

Source group: `group-007617-6465c1656f2a`
Grouped report: `Docs/researches/groups/group-007617-6465c1656f2a_research.md`

## `sources/pkg-config/glib/glib/gmem.h`
- Declares GLib’s memory API, allocator vtable, and convenience allocation macros.
- Important symbols: `GMemVTable`, `g_malloc/g_malloc0/g_realloc`, `g_try_*`, overflow-safe `*_n` functions, `g_clear_pointer`, `g_mem_set_vtable`, `g_mem_is_system_malloc`, `glib_mem_profiler_table`, and macros `g_new`, `g_new0`, `g_renew`, `g_try_new*`.
- Dependencies are minimal: `gtypes.h` plus GLib compile/visibility macros. The header exposes ABI-affecting attributes like `G_GNUC_ALLOC_SIZE*`.
- Integration role: this is the main allocation interface consumed across GLib and user code. The `_G_NEW` / `_G_RENEW` macros opportunistically avoid runtime overflow helpers when the compiler can prove multiplication safety.
- Risks: allocator mixing is explicitly unsafe if a custom vtable is installed. `g_clear_pointer` requires the pointed-to storage to be pointer-sized and uses atomic exchange semantics, so misuse with non-pointer storage is invalid.
- Study notes: `G_MEM_ALIGN` is computed from pointer/long size, and the macro layer is a performance/diagnostic boundary: typed convenience on top, centralized checked implementations underneath.
