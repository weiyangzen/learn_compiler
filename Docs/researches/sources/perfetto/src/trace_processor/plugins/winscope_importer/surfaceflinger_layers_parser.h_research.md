# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_parser.h

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_parser.h`
- Purpose: declares parser entry point and helper methods for snapshot/layer/display insertion.
- Important symbols: `SnapshotId`, `LayerDecoder`, `DisplayDecoder` aliases; `INVALID_LAYER_STACK = 4294967295`.
- Dependencies: SurfaceFlinger pbzero, winscope computation helpers, storage/tables.
- Integration role: public interface for SurfaceFlinger snapshot ingestion.
- Risks: `INVALID_LAYER_STACK` is a magic sentinel duplicated here rather than named from proto/platform source.
- Study notes: helper split mirrors table layout: snapshot row, per-layer row, per-display row, per-display trace rect row.
