# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_extractor.h

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_extractor.h`
- Purpose: declares layer extraction helpers.
- Important symbols: `ExtractLayersById`, `ExtractLayersTopToBottom`, local aliases `LayersDecoder`/`LayerDecoder`.
- Dependencies: SurfaceFlinger layers pbzero types.
- Integration role: shared helper API for parser and tests.
- Risks: decoder aliases live in an unnamed namespace inside a header, giving per-translation-unit internal-linkage aliases; functional but stylistically unusual.
- Study notes: returns moved decoders by value, so callers should treat outputs as lightweight views over underlying proto bytes.
