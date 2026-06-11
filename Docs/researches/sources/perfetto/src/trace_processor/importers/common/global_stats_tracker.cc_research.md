# Research: sources/perfetto/src/trace_processor/importers/common/global_stats_tracker.cc

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/common/global_stats_tracker.cc`
Purpose: global writer-side facade for the `StatsTable`, keyed by stat definition plus optional machine/trace/index context.

Important symbols/configuration:
- Constructor interns stat metadata and eagerly zero-emits all global single-value stats.
- `Set*`/`Increment*`/`Get*` APIs handle single and indexed stats.
- `FindOrInsertRow` materializes or reuses storage rows with a side index.
- `ZeroSingleStatsForContext` prepopulates all single stats for a given scope/context with value 0.

Dependencies/integration:
- Relies on static arrays in `storage/stats.h` for names, descriptions, scopes, types, severities, and sources.
- Writes into `StatsTable` with contextual `machine_id` and `trace_id`.

Risks/study notes:
- Pre-zeroing is a compatibility mechanism for SQL/JSON consumers expecting all singleton stat rows to exist.
- Like metadata, scope/context enforcement is strict.
- Indexed stats remain sparse by design.
