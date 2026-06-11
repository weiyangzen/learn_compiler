# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-context-user-ns.c

Source group: `group-007374-75be81d6836a`
Grouped report: `Docs/researches/groups/group-007374-75be81d6836a_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-user-ns.c`
- Purpose: exposes user namespace inode.
- Important symbols: process-global `cached_user_ns`, `get_user_ns`, `lttng_context_user_ns_reset`, static `ctx_field`.
- Dependencies: `/proc/self/ns/user`; ring-buffer context APIs.
- Integration role: standard numeric namespace context.
- Risks: process-global cache assumes one relevant value per process lifetime between resets.
- Study notes: unlike cgroup/net/ipc/time/uts, this file does not use TLS.
