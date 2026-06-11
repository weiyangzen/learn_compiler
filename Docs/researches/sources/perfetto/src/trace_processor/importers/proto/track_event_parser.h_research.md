# Research: sources/perfetto/src/trace_processor/importers/proto/track_event_parser.h

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/track_event_parser.h`
Purpose: public surface for TrackEvent parsing after tokenization. It exposes descriptor/event parse methods and hides Chrome-specific and counter-specific helpers behind private methods.

Important symbols: `kReflectFields` is the hardcoded allowlist for reflection-imported TrackEvent fields; `friend class TrackEventEventImporter` indicates the detailed event importer reaches into parser internals. State held here includes `args_parser_`, many preinterned `StringId` keys, `ChromeStringLookup`, `reflect_fields_`, `ActiveChromeProcessesTracker`, and a lazily-created inline-callstack dummy mapping. Study note: most semantic richness in TrackEvent import is encoded as interned arg-key members on this class.
