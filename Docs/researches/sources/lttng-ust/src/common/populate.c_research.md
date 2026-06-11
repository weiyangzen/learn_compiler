# Research: sources/lttng-ust/src/common/populate.c

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/populate.c`
- Interprets the `LTTNG_UST_MAP_POPULATE_POLICY` environment variable into a process-wide mapping prepopulation policy.
- Internal enum values are `POPULATE_NONE`, `POPULATE_CPU_POSSIBLE`, and `POPULATE_UNKNOWN`; lazy init caches the parsed result in `map_populate_policy`.
- `lttng_ust_map_populate_is_enabled()` and `_cpu_is_enabled()` currently reduce to boolean enablement, with `_cpu_is_enabled()` only validating non-negative CPUs for now.
- Integration role is in ring-buffer shared-memory allocation. Risks: init is unsynchronized but benign, unknown strings degrade to disabled with a warning, and future CPU-mask-aware behavior is only hinted at by comments.
