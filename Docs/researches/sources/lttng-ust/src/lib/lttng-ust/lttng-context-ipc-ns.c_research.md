# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-context-ipc-ns.c

Source group: `group-007374-75be81d6836a`
Grouped report: `Docs/researches/groups/group-007374-75be81d6836a_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-ipc-ns.c`
- Purpose: exposes the current IPC namespace inode as context.
- Important symbols: TLS `cached_ipc_ns`, `get_ipc_ns`, `lttng_context_ipc_ns_reset`, `lttng_ust_ipc_ns_init_thread`, static `ctx_field`.
- Dependencies: procfs namespace paths, thread ID fallback via `lttng_gettid`, URCU TLS.
- Integration role: same pattern as other namespace contexts, with `get_value` feeding bytecode lookups.
- Risks: stale cached `NS_INO_UNAVAILABLE` until reset; procfs absence degrades permanently for the thread until reset.
- Study notes: uses per-thread cache because IPC namespace can change via `setns`/`clone`/`unshare`.
