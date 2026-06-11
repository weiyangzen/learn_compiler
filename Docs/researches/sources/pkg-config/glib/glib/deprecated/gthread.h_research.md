# Research: sources/pkg-config/glib/glib/deprecated/gthread.h

Source group: `group-007610-6a80f046e071`
Grouped report: `Docs/researches/groups/group-007610-6a80f046e071_research.md`

## `sources/pkg-config/glib/glib/deprecated/gthread.h`
- Purpose: deprecated thread header exposing legacy enums, structs, macros, globals, and function declarations.
- Important symbols: `GThreadPriority`, legacy `_GThread` layout, `GThreadFunctions` vtable, `GStaticMutex`, `GStaticRecMutex`, `GStaticRWLock`, `GStaticPrivate`, `g_thread_supported()` hardcoded to `1`, many `GLIB_DEPRECATED_IN_2_32[_FOR]` declarations.
- Dependencies: wraps modern `<glib/gthread.h>`; conditionally includes `<pthread.h>` for ABI-compatible field shapes on non-Windows.
- Integration role: preserves source and binary compatibility for pre-2.32 thread code; macros like `g_static_mutex_lock()` delegate directly to modern mutex calls.
- Risks: exposed legacy struct layouts are ABI constraints; some deprecation replacement annotations look slightly inconsistent (`g_static_rec_mutex_try_lock` vs declared `trylock`, `g_rec_mutex_free` naming); `g_thread_supported()` being constant may mask old initialization assumptions.
- Study notes: header deliberately keeps platform-specific padding/unused fields to preserve binary layout, not semantics.
