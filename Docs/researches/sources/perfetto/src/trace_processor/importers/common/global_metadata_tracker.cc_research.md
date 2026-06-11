# Research: sources/perfetto/src/trace_processor/importers/common/global_metadata_tracker.cc

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/common/global_metadata_tracker.cc`
Purpose: manages global metadata rows across machine/trace scopes, including update-in-place for singletons and dynamic keys.

Important symbols/configuration:
- Constructor interns all static metadata names and key-type names.
- `SetMetadata` updates or inserts `kSingle` metadata, with special handling for `trace_uuid`:
  - mirrors value into a crash key;
  - upgrades a preexisting global `trace_uuid` row to trace-scoped when trace id becomes known.
- `AppendMetadata` inserts `kMulti` entries.
- `GetMetadata` reads back supported singleton values.
- `SetDynamicMetadata` allows arbitrary string keys.

Dependencies/integration:
- Uses metadata schema arrays (`kNames`, `kKeyTypes`, `kScopes`, `kValueTypes`) from storage metadata definitions.
- Writes directly to `MetadataTable`.

Risks/study notes:
- Only `kInt`, `kString`, and `kJson` writes are supported here; unsupported `Variadic` types fatal.
- Scope enforcement is strict via `PERFETTO_CHECK`.
- `trace_uuid` special-casing is important for startup ordering between storage setup and trace-id assignment.
