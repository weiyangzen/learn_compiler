# Research: sources/perfetto/src/trace_processor/types/version_number.h

Source group: `group-007539-0e5f5706524d`
Grouped report: `Docs/researches/groups/group-007539-0e5f5706524d_research.md`

## `sources/perfetto/src/trace_processor/types/version_number.h`
- Purpose: tiny comparable `{major, minor}` kernel/software version struct.
- Important symbols: `VersionNumber`, `operator==`, `<`, `>=`.
- Dependencies/integration: used by `task_state` and `gfp_flags` to choose version-specific decoding behavior.
- Risks/study notes: no patch component; comparison granularity is intentionally coarse.
