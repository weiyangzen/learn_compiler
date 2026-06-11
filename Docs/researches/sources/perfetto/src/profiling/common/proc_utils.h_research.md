# Research: sources/perfetto/src/profiling/common/proc_utils.h

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/profiling/common/proc_utils.h`
- Purpose: declares profiling `/proc` utilities and the `Uids` struct.
- Important symbols: template `ForEachPid`, status/cmdline helpers, PID discovery APIs, and temporary `glob_aware` wrapper namespace.
- Dependencies/integration: exposes both old exact-cmdline and newer glob-aware search paths to profiler implementations.
- Risks/study notes: `ForEachPid` is inline/template and directly scans `/proc`; callers inherit its behavior of silently skipping non-numeric directory entries and logging fatal/error only if `/proc` cannot be opened.
