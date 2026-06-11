# Research: sources/mold/test/range-extension-thunk2.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/range-extension-thunk2.sh`
Purpose: stress test for thunk generation in a large call graph with many huge spacing functions. Important symbols/config: functions `f0`..`f19` interleave `.space` fillers of 1MB and 8MB; runtime must print the full expected walk. Dependencies/integration: exercises repeated long-range call stitching. Risks/study notes: a good synthetic model for branch-range exhaustion.
