# Research: sources/lttng-modules/src/lttng-context-interruptible.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-interruptible.c`
- Purpose: exposes `probe_ctx->interruptible` as an `int8_t` context field.
- Important symbols: `interruptible_record`, `interruptible_get_value`, static field name `"interruptible"`.
- Dependencies/integration: depends on `lttng_kernel_probe_ctx` being populated by the instrumentation path.
- Risks/study notes: value `-1` is documented here as “unknown”, so consumers should not treat it as boolean-only.
