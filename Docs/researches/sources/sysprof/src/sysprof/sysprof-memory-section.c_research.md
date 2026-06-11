# Research: sources/sysprof/src/sysprof/sysprof-memory-section.c

Source group: `group-007640-0eb29006387d`
Grouped report: `Docs/researches/groups/group-007640-0eb29006387d_research.md`

## `sources/sysprof/src/sysprof/sysprof-memory-section.c`
Purpose: memory analysis section, including leak detection and a memory callgraph view. Important symbols: `session_set()` spawns a background `GTask`; worker fetches allocation bitset, runs `sysprof_leak_detector_detect()`, then builds a bitset-index model over the document; readable `leaks` property exposes the result model. Dependencies: section/session/document internals, leak detector, bitset index, memory callgraph view, chart/value-axis/XY helpers. Integration role: async analysis section that augments recorded memory data with detected leaks. Risks/study notes: no cancellation path is wired; if session changes rapidly, stale async results could race unless higher-level lifetimes prevent it.
