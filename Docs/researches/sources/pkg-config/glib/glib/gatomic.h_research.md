# Research: sources/pkg-config/glib/glib/gatomic.h

Source group: `group-007611-f4169debe4d7`
Grouped report: `Docs/researches/groups/group-007611-f4169debe4d7_research.md`

## `sources/pkg-config/glib/glib/gatomic.h`
- Declares the public atomic API and, on GCC lock-free builds, replaces many calls with statement-expression macros that directly emit `__sync_*` builtins plus size/type assertions.
- Important symbols: `g_atomic_int_*`, `g_atomic_pointer_*`, availability annotations (`GLIB_AVAILABLE_IN_*`), and macro wrappers using `G_STATIC_ASSERT`, `G_GNUC_EXTENSION`, and explicit casts to keep pointer-sized operations type-checked.
- Dependencies/config: gated by `__GLIB_H_INSIDE__`/`GLIB_COMPILATION`; fast-path macros require both `G_ATOMIC_LOCK_FREE` and `__GCC_HAVE_SYNC_COMPARE_AND_SWAP_4`; otherwise macros forward to the real function symbols in `gatomic.c`.
- Integration role: this header is the main ABI surface consumers include; the macro path avoids call overhead and enforces operand widths at compile time.
- Risks/study notes: pointer macros assume pointee size equals `gpointer`; fallback macros rely on the “macro does not recursively expand itself” trick to reach the function symbol; the deprecation annotation names `g_atomic_add`, which looks inconsistent with the actual replacement function `g_atomic_int_add()`.
