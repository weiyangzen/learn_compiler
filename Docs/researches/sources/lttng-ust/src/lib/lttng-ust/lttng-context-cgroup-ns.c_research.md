# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-context-cgroup-ns.c

Source group: `group-007374-75be81d6836a`
Grouped report: `Docs/researches/groups/group-007374-75be81d6836a_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-cgroup-ns.c`
- Purpose: exposes the current cgroup namespace inode as an event context field.
- Important symbols: TLS cache `cached_cgroup_ns`, `get_cgroup_ns`, `lttng_context_cgroup_ns_reset`, static `ctx_field`, `lttng_add_cgroup_ns_to_ctx`, `lttng_ust_cgroup_ns_init_thread`.
- Dependencies: `/proc/thread-self/ns/cgroup` or `/proc/self/task/<tid>/ns/cgroup`; URCU TLS; ring-buffer context APIs; `common/ns.h` constants.
- Integration role: plugs into the generic context system via `lttng_ust_context_append`; `get_value` makes it usable by bytecode context reads too.
- Risks: cache must be reset when namespace membership changes; fallback path depends on procfs availability; failures cache `NS_INO_UNAVAILABLE` until reset.
- Study notes: per-thread TLS is appropriate because cgroup namespace can vary by thread.
