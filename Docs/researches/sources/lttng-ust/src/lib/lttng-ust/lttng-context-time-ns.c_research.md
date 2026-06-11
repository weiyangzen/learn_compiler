# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-context-time-ns.c

Source group: `group-007374-75be81d6836a`
Grouped report: `Docs/researches/groups/group-007374-75be81d6836a_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-time-ns.c`
- Purpose: exposes time namespace inode.
- Important symbols: TLS `cached_time_ns`, `get_time_ns`, `lttng_context_time_ns_reset`, `lttng_ust_time_ns_init_thread`, static `ctx_field`.
- Dependencies: procfs namespace paths, `lttng_gettid`, URCU TLS.
- Integration role: built-in namespace context with normal `get_size`/`record`/`get_value` callbacks.
- Risks: same thread-local cache staleness pattern as other namespace contexts; comments note time namespace membership changes differently from most others.
- Study notes: probes `/proc/thread-self/ns/time` first for newer kernels.
