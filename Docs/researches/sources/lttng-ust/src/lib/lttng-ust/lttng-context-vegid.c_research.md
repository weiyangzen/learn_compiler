# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-context-vegid.c

Source group: `group-007374-75be81d6836a`
Grouped report: `Docs/researches/groups/group-007374-75be81d6836a_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-vegid.c`
- Purpose: exposes effective group ID with caching.
- Important symbols: `cached_vegid`, `get_vegid`, `lttng_context_vegid_reset`, static `ctx_field`.
- Dependencies: `getegid`, `common/creds.h` sentinels, ring-buffer context APIs.
- Integration role: built-in credential context for events and bytecode.
- Risks: cache is process-global and must be reset after credential changes; comments rely on NPTL semantics to justify process-wide caching.
- Study notes: unlike namespace contexts, no procfs or TLS is needed.
