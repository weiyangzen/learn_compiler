# Research: sources/lttng-modules/src/lttng-clock.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-clock.c`
- Purpose: manages registration and lifetime of an optional trace-clock plugin module.
- Important symbols: exported global `lttng_trace_clock`, mutex-protected `lttng_clock_register_plugin()`, `lttng_clock_unregister_plugin()`, `lttng_clock_ref()`, `lttng_clock_unref()`.
- Dependencies/integration: uses module refcounting via `try_module_get()`/`module_put()` and `WRITE_ONCE` publication of the active clock implementation.
- Risks/study notes: only one plugin can exist and it cannot be swapped while `clock_used` is nonzero; failed `try_module_get()` forcibly clears the plugin pointer, which avoids dangling use but drops the clock.
