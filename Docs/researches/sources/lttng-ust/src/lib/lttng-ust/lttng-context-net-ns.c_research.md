# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-context-net-ns.c

Source group: `group-007374-75be81d6836a`
Grouped report: `Docs/researches/groups/group-007374-75be81d6836a_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-net-ns.c`
- Purpose: exposes network namespace inode.
- Important symbols: TLS `cached_net_ns`, `get_net_ns`, `lttng_context_net_ns_reset`, `lttng_ust_net_ns_init_thread`, static `ctx_field`.
- Dependencies: procfs namespace lookup, `lttng_gettid`, URCU TLS.
- Integration role: standard namespace context with bytecode-visible `get_value`.
- Risks: same cache staleness/fallback concerns as other thread-scoped namespace contexts.
- Study notes: probes `/proc/thread-self/ns/net` first, then older `/proc/self/task/<tid>/ns/net`.
