# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-context-procname.c

Source group: `group-007374-75be81d6836a`
Grouped report: `Docs/researches/groups/group-007374-75be81d6836a_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-procname.c`
- Purpose: exposes thread/process name as a fixed-size text array context, with TLS caching and limited recursion protection.
- Important symbols: TLS `cached_procname`, `procname_nesting`, `wrapper_getprocname`, `lttng_ust_context_procname_reset`, static `ctx_field`, `lttng_ust_procname_init_thread`.
- Dependencies: `lttng_pthread_getname_np`, URCU TLS, `LTTNG_UST_ABI_PROCNAME_LEN`.
- Integration role: built-in string context recorded directly as a fixed-length char array and returned as `value->u.str` for context consumers.
- Risks: cache is stale if name changes after first use unless reset is called; recursion guard only supports nesting depth 2 and otherwise returns `"<unknown>"`.
- Study notes: reset order deliberately clears both cache layers and nesting counters; `get_size` is constant because metadata type is a fixed-length text array.
