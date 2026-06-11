# Research: sources/perfetto/src/trace_processor/importers/gecko/gecko_trace_parser.cc

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/gecko/gecko_trace_parser.cc`
- Purpose: consumes sorted Gecko events and writes threads, samples, and markers into Perfetto tables/trackers.
- Important symbols: `kFirefoxMarkerBlueprint`, `ParseThreadMetadata`, `ParseStackSample`, `ParseMarker`, and top-level `Parse`.
- Dependencies: `ProcessTracker`, `SliceTracker`, `TrackTracker`, `StackProfileTracker`, JSON arg flattener, storage tables.
- Integration role: back-end for Gecko importer after tokenizer has resolved stacks, names, and timestamps.
- Risks: interval start/end markers rely on slice-tracker LIFO matching by `(utid, category, name)` only; concurrent same-name markers on a track are called out as malformed/uncommon and may mismatch.
- Study notes: marker `data` is flattened under a `data.*` namespace, preserving raw nested JSON semantics as Perfetto args.
