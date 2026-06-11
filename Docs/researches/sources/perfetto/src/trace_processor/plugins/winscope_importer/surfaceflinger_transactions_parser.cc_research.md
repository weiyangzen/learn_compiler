# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_transactions_parser.cc

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_transactions_parser.cc`
- Purpose: parses SurfaceFlinger transaction trace entries into snapshot rows, per-transaction/per-layer/per-display rows, decoded flag tables, and generic args.
- Important symbols: `Parse` handles snapshot-level row plus loops over transactions, added/destroyed layers/displays; `ParseTransaction` distinguishes noop/layer/display changes; `AddLayerChangedRow` and `ParseDisplayState` lazily assign `flags_id` groups and populate `SurfaceFlingerTransactionFlagTable`; `AddArgs` optionally appends selected parent transaction fields.
- Dependencies: SurfaceFlinger transaction pbzero protos, args/stats infrastructure, string pool, winscope proto mapping.
- Integration role: turns opaque transaction traces into queryable relational data with searchable raw protos and normalized flag strings.
- Risks: repeated base64 storage is heavy; layer/display flag-id spaces are shared by counting both maps, so identity is stable only within one parser instance; there is a duplicated `eShadowRadiusChanged` entry in `all_flags_low`.
- Study notes: `AddArgs` enriches row args with transaction-level apply-token/barrier fields (`allowed_fields = {10, 11}`) when available.
