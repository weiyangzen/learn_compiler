# Research: sources/sysprof/src/sysprof/sysprof-storage-section.c

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-storage-section.c`
Purpose: Section that builds disk read/write counter pairs for storage visualization.
Important symbols/configuration: Keeps `GListStore *pairs` of `SysprofPair`; `session_set` scans document counters for category `"Disk"` and names starting with `"Total Reads ("`, then looks up corresponding `"Total Writes (...)"`.
Dependencies/integration: Uses `SysprofSection` session hook, document counter enumeration, and UI template types like `SysprofChart`/`SysprofDuplexLayer`.
Risks/study notes: Pairing relies on string conventions in counter names; stale pairs are only cleared when session becomes `NULL`, not explicitly before repopulating on non-NULL session changes.
