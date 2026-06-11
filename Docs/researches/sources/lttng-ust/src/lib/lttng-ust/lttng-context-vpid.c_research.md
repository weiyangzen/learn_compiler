# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-context-vpid.c

Source group: `group-007374-75be81d6836a`
Grouped report: `Docs/researches/groups/group-007374-75be81d6836a_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-vpid.c`
- Purpose: exposes virtual/process PID with simple caching.
- Important symbols: `cached_vpid`, `wrapper_getvpid`, `lttng_context_vpid_reset`, static `ctx_field`.
- Dependencies: `getpid`, ring-buffer context APIs.
- Integration role: standard PID context, returned as signed numeric value.
- Risks: cache must be reset after fork/clone because child PID differs.
- Study notes: cache sentinel is `0`, assuming PID zero is not a valid userspace process PID.
