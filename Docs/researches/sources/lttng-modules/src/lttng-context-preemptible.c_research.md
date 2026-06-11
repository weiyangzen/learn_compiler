# Research: sources/lttng-modules/src/lttng-context-preemptible.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-preemptible.c`
- Purpose: exposes whether execution is preemptible at the instrumentation point.
- Important symbols: `LTTNG_PREEMPT_DISABLE_NESTING`, `preemptible_record`, `preemptible_get_value`, `preempt_count()`.
- Dependencies/integration: encodes LTTng-specific expectation that tracing contributes two levels of preempt disable nesting.
- Risks/study notes: `WARN_ON_ONCE` documents this invariant; if internals change, semantics here may silently drift.
