# Research: sources/systemtap/runtime/map.c

Source group: `group-007657-7e512726aee1`
Grouped report: `Docs/researches/groups/group-007657-7e512726aee1_research.md`

## `sources/systemtap/runtime/map.c`
- Core generic map implementation: intrusive entry lists, hash buckets, pool/free-list management, sorting, per-CPU aggregation, and primitive value update helpers.
- Key functions: iteration (`_stp_map_start`, `_stp_map_iter`, `_stp_map_iterdel`), clear, sort/sortn, `_stp_pmap_agg`, node creation/deletion, and primitive setters for int64/string/stat values.
- Integration role: the runtime engine underneath all generated map specializations from `map-gen.c`.
- Risks/study notes: no locking in this file; callers must serialize access. Wrapping behavior reuses the oldest live node when the pool is exhausted. Statistical aggregation includes explicit variance recomputation using a total-variance formula.
