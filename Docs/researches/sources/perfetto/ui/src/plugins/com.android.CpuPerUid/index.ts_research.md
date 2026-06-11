# Research: sources/perfetto/ui/src/plugins/com.android.CpuPerUid/index.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.CpuPerUid/index.ts`
- Purpose: registers CPU-per-UID counter groups, including summary cluster totals and per-package/per-cluster tracks.
- Key symbols: `_topLevelGroup`, `addCpuPerUidTrack()`, `addSummaryCpuCounters()`, `addCpuCounters()`, `clusterName()`.
- Dependencies: `android.cpu.cpu_per_uid` module, `CounterTrack`, `TrackNode`, `StandardGroupsPlugin`.
- Integration role: builds a top-level “CPU per UID” workspace subtree from tables created by the stdlib module.
- Risks/study notes: `yOverrideMaximum: 100` with `unit: 'ms'` and `yMode: 'rate'` is slightly non-obvious and worth checking against counter semantics; summary and per-UID groups are only created when backing queries return rows.
