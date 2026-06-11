# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-context-pid-ns.c

Source group: `group-007374-75be81d6836a`
Grouped report: `Docs/researches/groups/group-007374-75be81d6836a_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-pid-ns.c`
- Purpose: exposes PID namespace inode.
- Important symbols: process-global `cached_pid_ns`, `get_pid_ns`, `lttng_context_pid_ns_reset`, static `ctx_field`.
- Dependencies: `/proc/self/ns/pid`; ring-buffer context APIs.
- Integration role: numeric built-in context usable by metadata/filters.
- Risks: cache assumes process-wide namespace identity; failures are cached until reset.
- Study notes: comments explain PID namespace changes only across fork/clone-related transitions.
