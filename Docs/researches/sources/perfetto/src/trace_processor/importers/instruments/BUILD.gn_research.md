# Research: sources/perfetto/src/trace_processor/importers/instruments/BUILD.gn

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/instruments/BUILD.gn`
- Purpose: build rules for macOS Instruments importer pieces, gated by feature flag.
- Important symbols/configuration: always-built `source_set("row")`; conditional `source_set("instruments")` under `enable_perfetto_trace_processor_mac_instruments`.
- Dependencies: Expat, base/public/trace_processor headers, trace protos, storage/sorter/types/common importer utilities.
- Integration role: separates shared row types from optional parser/tokenizer implementation compiled only when mac Instruments support is enabled.
- Risks: feature-flag mismatch is guarded in source with `#error`, so GN/build config must be correct.
