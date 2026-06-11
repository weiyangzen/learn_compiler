# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-context-mnt-ns.c

Source group: `group-007374-75be81d6836a`
Grouped report: `Docs/researches/groups/group-007374-75be81d6836a_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-mnt-ns.c`
- Purpose: exposes mount namespace inode.
- Important symbols: process-global `cached_mnt_ns`, `get_mnt_ns`, `lttng_context_mnt_ns_reset`, static `ctx_field`, `lttng_add_mnt_ns_to_ctx`.
- Dependencies: `/proc/self/ns/mnt`; ring-buffer context APIs; `common/ns.h`.
- Integration role: built-in namespace context added to session/event contexts.
- Risks: cache is process-global, so correctness assumes mount namespace is effectively process-wide for this tracer usage; unavailable procfs caches a zero sentinel.
- Study notes: unlike thread-scoped namespace files, no TLS is used here.
