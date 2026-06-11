# Research: sources/perfetto/src/trace_processor/importers/proto/android_probes_parser.h

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/android_probes_parser.h`
- Purpose: declares the detailed Android probes parsing surface.
- Key API: per-domain `Parse*` methods for rails, logs, statsd metadata, game interventions, battery, energy, entity residency, display state, sysprops, aflags, and Bluetooth events.
- State: stores context/tracker plus a large set of pre-interned `StringId` constants used as arg keys and normalized enum strings.
- Study notes: header reveals parser is performance-oriented through cached IDs and single shared `ArgsTracker`.
