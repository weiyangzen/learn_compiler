# Research: sources/perfetto/src/trace_processor/importers/proto/android_probes_parser.cc

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/android_probes_parser.cc`
- Purpose: implements detailed parsing for Android battery, power rails, energy breakdowns, Android logs, game interventions, system properties, Bluetooth trace events, and aflags.
- Key symbols: `MapToFriendlyPowerRailName`; many `Parse*` methods; `ArgsTracker` for rail packet metadata and Bluetooth slice args; track blueprints for counters/slices; enum-to-`StringId` mappers for aflags fields.
- Dependencies/integration: deeply tied to `TrackTracker`, `EventTracker`, `SliceTracker`, `MetadataTracker`, `ProcessTracker`, `ImportLogsTracker`, `StatsTracker`, and `AndroidProbesTracker`.
- Risks/study notes: combines raw field parsing with domain-specific normalization; some parsing paths silently skip bad clock conversions or unmapped values; Android log message reconstruction concatenates args into a fixed 4096-byte buffer and truncates via `SprintfTrunc`.
