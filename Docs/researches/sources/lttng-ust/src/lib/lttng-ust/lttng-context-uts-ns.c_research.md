# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-context-uts-ns.c

Source group: `group-007374-75be81d6836a`
Grouped report: `Docs/researches/groups/group-007374-75be81d6836a_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-uts-ns.c`
- Purpose: exposes UTS namespace inode.
- Important symbols: TLS `cached_uts_ns`, `get_uts_ns`, `lttng_context_uts_ns_reset`, `lttng_ust_uts_ns_init_thread`, static `ctx_field`.
- Dependencies: procfs namespace paths, thread ID fallback, URCU TLS.
- Integration role: standard thread-scoped namespace context usable in filters/captures.
- Risks: cached failure/unavailable values persist until reset; relies on procfs namespace files.
- Study notes: follows the same implementation template as `ipc_ns`, `net_ns`, `time_ns`, and `cgroup_ns`.
