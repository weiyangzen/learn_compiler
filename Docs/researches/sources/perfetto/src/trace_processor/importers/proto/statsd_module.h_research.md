# Research: sources/perfetto/src/trace_processor/importers/proto/statsd_module.h

Source group: `group-007516-078a7a293bcb`
Grouped report: `Docs/researches/groups/group-007516-078a7a293bcb_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/statsd_module.h`
Defines the module surface: register-on-field, tokenize, parse, plus helpers for atom naming and track interning. State is minimal but important: cached atom-name strings, a descriptor index into the shared pool, `ProtoToArgsParser`, and an optional track ID. Integration role is conventional `ProtoImporterModule` participation, with timestamp splitting happening at tokenize time rather than parse time.
