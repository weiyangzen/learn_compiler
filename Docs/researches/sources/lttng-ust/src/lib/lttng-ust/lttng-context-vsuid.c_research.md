# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-context-vsuid.c

Source group: `group-007374-75be81d6836a`
Grouped report: `Docs/researches/groups/group-007374-75be81d6836a_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-vsuid.c`
- Purpose: exposes saved set-user ID with caching.
- Important symbols: `cached_vsuid`, `get_vsuid`, `lttng_context_vsuid_reset`, static `ctx_field`.
- Dependencies: `getresuid`, `common/creds.h`, ring-buffer context APIs.
- Integration role: built-in credential context.
- Risks: same as `vsgid`: failure leaves sentinel semantics, and reset discipline matters after credential changes.
- Study notes: returns via `u64` even though metadata type follows `uid_t`.
