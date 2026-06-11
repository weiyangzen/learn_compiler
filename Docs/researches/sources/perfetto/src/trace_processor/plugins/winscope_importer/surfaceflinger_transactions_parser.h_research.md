# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_transactions_parser.h

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_transactions_parser.h`
- Purpose: declares transaction parser helpers and caches for decoded flag groups.
- Important symbols: `layer_flag_ids_`, `display_flag_ids_`, helper methods for added/noop/layer/display cases and flag decoding.
- Dependencies: winscope tables, descriptors, `ProtoToArgsParser`.
- Integration role: public entry point for SurfaceFlinger transaction packet ingestion.
- Risks: flag-id caches are parser-instance state, so ids are not globally canonical unless parser lifetime matches trace lifetime.
- Study notes: helper split closely follows trace schema concepts: snapshot, transaction, layer change, display change, flags.
