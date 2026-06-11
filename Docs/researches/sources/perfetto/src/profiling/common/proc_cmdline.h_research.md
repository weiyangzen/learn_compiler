# Research: sources/perfetto/src/profiling/common/proc_cmdline.h

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/profiling/common/proc_cmdline.h`
- Purpose: public header for the newer glob-aware cmdline helpers.
- Important symbols: the three helper declarations and usage comments describing argv0/binname extraction flow.
- Dependencies/integration: namespaced under `profiling::glob_aware` to coexist with older `proc_utils` behavior during migration.
- Risks/study notes: header itself documents semantic transition; callers must pass non-null pointers/C strings but empty strings are allowed.
