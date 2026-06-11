# Research: sources/perfetto/src/trace_redaction/collect_system_info.h

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/collect_system_info.h`
- Purpose: declares collection of system info and synthesis of replacement thread identities.
- Important symbols: `CollectSystemInfo`, `BuildSyntheticThreads`.
- Dependencies: `trace_redaction_framework.h`.
- Integration role: collector/build primitives feeding redaction modes that collapse non-package threads into synthetic placeholders.
- Risks/study notes: comments reference `BuildThreadMap`, which is not visible in this subset and suggests older naming/design residue.
