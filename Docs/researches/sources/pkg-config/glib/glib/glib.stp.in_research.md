# Research: sources/pkg-config/glib/glib/glib.stp.in

Source group: `group-007616-85fd725b4fe1`
Grouped report: `Docs/researches/groups/group-007616-85fd725b4fe1_research.md`

## `sources/pkg-config/glib/glib/glib.stp.in`
- **Purpose:** SystemTap probe definitions for GLib runtime tracing.
- **Important symbols:** Global associative array `gquarks`; probe aliases like `glib.quark_new`, `glib.mem_alloc`, `glib.mem_free`, `glib.mem_realloc`, `glib.slice_alloc`, `glib.slice_free`.
- **Dependencies/integration:** Attaches to statically named USDT markers in `libglib-2.0.so.0.@LT_CURRENT@.@LT_REVISION@` under `@ABS_GLIB_RUNTIME_LIBDIR@`. Relies on probe marks such as `quark__new`, `mem__alloc`, `slice__free`.
- **Risks:** Probe paths and SONAME/version placeholders must match the built library exactly; instrumentation is ABI/version-sensitive.
- **Study notes:** The first probe caches quark strings by `(pid(), $arg2)` for later consumers. The public `probe glib.*` aliases mostly normalize arguments into `probestr` and named fields.
