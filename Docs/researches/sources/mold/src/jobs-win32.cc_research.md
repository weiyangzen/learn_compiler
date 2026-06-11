# Research: sources/mold/src/jobs-win32.cc

Source group: `group-007379-729c9fa6e128`
Grouped report: `Docs/researches/groups/group-007379-729c9fa6e128_research.md`

## `sources/mold/src/jobs-win32.cc`

- Purpose: Windows stub for the global-lock feature.
- Important symbols: `acquire_global_lock()` and `release_global_lock()` are empty.
- Dependencies: none beyond namespace placement.
- Integration role: keeps the cross-platform interface consistent while disabling the Unix lock behavior on Windows.
- Risks: no process-throttling equivalent exists here.
- Study notes: intentionally minimal.
