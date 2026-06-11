# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-context-vsgid.c

Source group: `group-007374-75be81d6836a`
Grouped report: `Docs/researches/groups/group-007374-75be81d6836a_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-vsgid.c`
- Purpose: exposes saved set-group ID with caching.
- Important symbols: `cached_vsgid`, `get_vsgid`, `lttng_context_vsgid_reset`, static `ctx_field`.
- Dependencies: `getresgid`, `common/creds.h`, ring-buffer context APIs.
- Integration role: built-in credential context for traces and filters.
- Risks: if `getresgid` fails, sentinel may remain cached and reported; cache-reset responsibility remains external.
- Study notes: unlike `vegid`/`vgid`, value acquisition requires a 3-ID syscall.
