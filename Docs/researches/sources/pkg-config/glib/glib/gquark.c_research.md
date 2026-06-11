# Research: sources/pkg-config/glib/glib/gquark.c

Source group: `group-007618-d121e82f7dcd`
Grouped report: `Docs/researches/groups/group-007618-d121e82f7dcd_research.md`

## `sources/pkg-config/glib/glib/gquark.c`
Implements the global quark/interned-string registry: string-to-id via `quark_ht`, id-to-string via `quarks[]`, with locking for mutation and atomic reads for lockless lookup. Important symbols are `g_quark_from_string`, `g_quark_from_static_string`, `g_quark_try_string`, `g_quark_to_string`, and the interning helpers; `quark_strdup()` uses block allocation for short strings, and `quark_new()` intentionally leaks old pointer arrays when growing to preserve lockless readers. Dependencies are GLib hash tables, atomics, locks, slice/memory utilities, and tracing hooks. Risks: global lifetime is effectively process-long, `from_static_string` is unsafe for unloadable module storage, and the design trades bounded leaks for read-side simplicity.
