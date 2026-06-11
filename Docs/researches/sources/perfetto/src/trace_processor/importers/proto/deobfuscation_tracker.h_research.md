# Research: sources/perfetto/src/trace_processor/importers/proto/deobfuscation_tracker.h

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/deobfuscation_tracker.h`
Declares the persistent tracker and `NameInPackage` key type used to index Java frames by symbol plus package. Important API is `AddDeobfuscationMapping` and `OnEventsFullyExtracted`; all transformation helpers are private. Integration role is shared state attached to `TraceProcessorContext` via `context->deobfuscation_tracker`. Study note: mappings are stored as copied `TraceBlob`s, so raw packet bytes survive until final rewrite.
