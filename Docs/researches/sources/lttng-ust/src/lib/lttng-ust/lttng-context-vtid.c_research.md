# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-context-vtid.c

Source group: `group-007374-75be81d6836a`
Grouped report: `Docs/researches/groups/group-007374-75be81d6836a_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-vtid.c`
- Purpose: exposes thread ID with per-thread TLS caching.
- Important symbols: TLS `cached_vtid`, `wrapper_getvtid`, `lttng_context_vtid_reset`, `lttng_ust_vtid_init_thread`, static `ctx_field`.
- Dependencies: `lttng_gettid`, URCU TLS, ring-buffer context APIs.
- Integration role: thread-scoped built-in numeric context.
- Risks: child after fork must clear TLS cache; stale value persists otherwise.
- Study notes: this is the TID analogue to `vpid`, but TLS-backed because TID is inherently thread-specific.
