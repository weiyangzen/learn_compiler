# Research: sources/mold/test/gdb-index-deterministic.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/gdb-index-deterministic.sh`
Purpose: regression for deterministic `.gdb_index` output under parallel generation. Important symbols/config: 24 translation units stress per-name CU list merging; five shared-library builds must `cmp` identical. Dependencies/integration: focuses on concurrency determinism rather than runtime behavior. Risks/study notes: comments explicitly identify parallel writer scheduling as prior risk.
