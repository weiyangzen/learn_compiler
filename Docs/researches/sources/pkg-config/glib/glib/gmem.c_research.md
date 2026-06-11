# Research: sources/pkg-config/glib/glib/gmem.c

Source group: `group-007617-6465c1656f2a`
Grouped report: `Docs/researches/groups/group-007617-6465c1656f2a_research.md`

## `sources/pkg-config/glib/glib/gmem.c`
- Implements GLib’s allocator front-end: fatal allocators (`g_malloc`, `g_malloc0`, `g_realloc`), non-fatal “try” variants, overflow-checked `_n` helpers, allocator virtualization, and optional memory profiling.
- Important symbols: global `glib_mem_vtable`, `g_mem_set_vtable`, `g_mem_is_system_malloc`, `g_clear_pointer`, `SIZE_OVERFLOWS`, and profiler entry points `glib_mem_profiler_table` / `g_mem_profile`.
- Dependencies include GLib init/debug/thread facilities, trace hooks (`glib_trace.h`), and system allocation functions. `g_clear_pointer()` uses atomic pointer CAS from GLib threading primitives.
- Integration role: this file is foundational infrastructure used throughout GLib. Higher-level allocation macros in `gmem.h` route into these functions, and gnulib code in this subset is explicitly redirected to these allocators.
- Risks: allocation failure in the fatal APIs calls `g_error()`, which aborts; consumers must use `g_try_*` when recovery matters. `g_mem_set_vtable()` is global, mutable only once, and documented as startup-only; using it late can create allocator mismatch across the process.
- Study notes: profiler mode wraps allocations with two `gsize` header fields to track free count and size, intentionally “leaks” freed blocks to detect double frees, and prints bucketed statistics. Overflow protection is centralized in `_n` helpers and compile-time-aware macros in the header.
