# Research: sources/perfetto/src/trace_processor/importers/proto/android_cpu_per_uid_state.h

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/android_cpu_per_uid_state.h`
- Purpose: declares sequence-local state for Android CPU-per-UID incremental decoding.
- Key fields: `cluster_count` and `last_values` keyed by `(uid, cluster)`.
- Integration role: lets each intern sequence accumulate partial counter deltas independently before module-global totals are computed.
- Risks/study notes: `cluster_count` is not default-initialized in visible code, so correctness depends on packets providing it before use.
