# Research: sources/perfetto/src/trace_processor/plugins/storage_tables/storage_tables.h

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/storage_tables/storage_tables.h`
Purpose: declares the storage tables plugin entrypoint. Important symbol is `storage_tables::RegisterPlugin()`. Integration role: exposes all `TraceStorage` dataframes once registered. Risk/study note: comment documents pre-`GetPluginSet()` registration requirement and idempotence.
