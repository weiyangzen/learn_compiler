# Research: sources/perfetto/ui/src/public/exposed_commands.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/public/exposed_commands.ts`
- Purpose: centralizes command IDs that frontend code references directly.
- Important symbols: `CRITICAL_PATH_CMD`, `CRITICAL_PATH_LITE_CMD`.
- Integration role: makes hard couplings to command ids explicit and searchable.
- Risk/study note: the file exists because plugin/core API is insufficient in some places; comments frame it as a smell.
