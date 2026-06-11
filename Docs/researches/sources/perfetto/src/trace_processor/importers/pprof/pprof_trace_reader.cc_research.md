# Research: sources/perfetto/src/trace_processor/importers/pprof/pprof_trace_reader.cc

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/pprof/pprof_trace_reader.cc`
- Purpose: buffers a whole pprof profile proto, then converts mappings, functions, locations, symbols, sample types, and samples into Perfetto aggregate-profile tables.
- Key symbols: constructor interns stable fallback strings; `OnPushDataToSorter` is the real parse trigger; `ParseProfile` walks pprof sections in dependency order: string table, mappings, functions, locations/frames/symbols, sample types, then samples/callsites.
- Dependencies/integration: uses pprof pbzero decoders, `MappingTracker`, `StackProfileTracker`, storage tables (`symbol`, `aggregate_profile`, `aggregate_sample`, frame tables), and `BuildId`.
- Risks/study notes: entire file is buffered before parse; missing mappings create fresh dummy mappings per unresolved location; relative-PC derivation subtracts mapping start when possible but does not use richer pprof normalization fields; sample location order is reversed because pprof stores leaf first.
