# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-context-vgid.c

Source group: `group-007374-75be81d6836a`
Grouped report: `Docs/researches/groups/group-007374-75be81d6836a_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-vgid.c`
- Purpose: exposes real group ID with caching.
- Important symbols: `cached_vgid`, `get_vgid`, `lttng_context_vgid_reset`, static `ctx_field`.
- Dependencies: `getgid`, `common/creds.h`, ring-buffer context APIs.
- Integration role: built-in credential context.
- Risks: the cache check uses `cached_vgid` rather than the local snapshot `vgid`, which is subtle and worth scrutiny under concurrent resets/updates; otherwise same stale-cache assumptions as other credential contexts.
- Study notes: comment mentions UID-changing syscalls, but the field itself tracks GID.
