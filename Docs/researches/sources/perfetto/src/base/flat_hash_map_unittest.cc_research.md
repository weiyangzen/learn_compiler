# Research: sources/perfetto/src/base/flat_hash_map_unittest.cc

Source group: `group-007483-c78133e71a74`
Grouped report: `Docs/researches/groups/group-007483-c78133e71a74_research.md`

## `sources/perfetto/src/base/flat_hash_map_unittest.cc`
- Purpose: parameterized correctness/lifetime/regression tests for both `FlatHashMap` v1 and `FlatHashMapV2`.
- Important symbols: `MapSelector`, `MapProbeConfig`, probe-type suite, move-only `Key`/`Value` test types, plus tests for collisions, tombstones, iterator behavior, pointer stability, `Clear`, and rehash heuristics.
- Dependencies/integration/risks/study notes: this file reveals key design constraints: v1 supports full-table tombstone scenarios that v2 does not, existing-key insertions must not rehash, and tombstone thresholds trigger growth or compaction rehashes. Good entry point for understanding expected map semantics without reading implementation.
