# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-context-veuid.c

Source group: `group-007374-75be81d6836a`
Grouped report: `Docs/researches/groups/group-007374-75be81d6836a_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-veuid.c`
- Purpose: exposes effective user ID with caching.
- Important symbols: `cached_veuid`, `get_veuid`, `lttng_context_veuid_reset`, static `ctx_field`.
- Dependencies: `geteuid`, `common/creds.h`, ring-buffer context APIs.
- Integration role: built-in credential context.
- Risks: same process-global cache/reset assumptions as `vegid`.
- Study notes: `get_value` writes the UID into `u64`, not `s64`.
