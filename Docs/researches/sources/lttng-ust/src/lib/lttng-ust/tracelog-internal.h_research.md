# Research: sources/lttng-ust/src/lib/lttng-ust/tracelog-internal.h

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/tracelog-internal.h`
Purpose: shared formatting macros used by both `tracelog` and `tracef`. Important symbols: `LTTNG_UST_TRACELOG_VARARG`, `LTTNG_UST_TRACELOG_VALIST`, stack buffer `LTTNG_TRACE_PRINTF_BUFSIZE`, special-case `%s` fast path; deps: caller-provided `callback`, `caa_unlikely`, `vsnprintf`, `malloc/free`, `lttng_ust_runtime_bug_on`. Integration role: centralizes safe message assembly and dynamic fallback allocation for trace logging APIs; risk/study note: macros intentionally avoid needless `free`, but they still allocate on oversize messages and rely on callers to provide surrounding includes/types.
