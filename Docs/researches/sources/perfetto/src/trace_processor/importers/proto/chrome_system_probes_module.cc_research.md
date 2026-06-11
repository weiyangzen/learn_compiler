# Research: sources/perfetto/src/trace_processor/importers/proto/chrome_system_probes_module.cc

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/chrome_system_probes_module.cc`
Registers a proto importer module only for `TracePacket::process_stats` and forwards matching packets to `ChromeSystemProbesParser::ParseProcessStats`. The switch intentionally has a single handled field, reflecting the file’s scope separation from the larger system-probes parser for binary-size reasons. Dependencies are `ProtoImporterModule`, parser types, and the Chrome parser. Study note: module is pure dispatch; all semantic work lives in the parser.
