# Research: sources/perfetto/src/trace_processor/importers/common/global_metadata_tracker.h

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/common/global_metadata_tracker.h`
Purpose: declaration of a scoped metadata writer/reader across all traces and machines.

Important symbols/configuration:
- `MetadataEntry` side index keys rows by `(name, machine_id, trace_id)`.
- Public API separates singleton set/get, multi append, and dynamic-key set.
- `GetContextIds` centralizes scope-to-context validation.

Dependencies/integration:
- Works with generated `MetadataTable` row types and `storage/metadata.h` enumerations.

Risks/study notes:
- Side index only supports singleton dedup; multi-valued entries intentionally bypass it.
- Context scoping is part of the public contract; misuse becomes a hard check failure.
