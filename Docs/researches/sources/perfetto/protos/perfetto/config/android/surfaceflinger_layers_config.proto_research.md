# Research: sources/perfetto/protos/perfetto/config/android/surfaceflinger_layers_config.proto

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/android/surfaceflinger_layers_config.proto`
Defines `SurfaceFlingerLayersConfig` for `android.surfaceflinger.layers`. Important symbols are `Mode` (`ACTIVE`, `GENERATED`, `DUMP`, bugreport-only, `PROTOVM`) and repeated `TraceFlag` values for input/composition/etc. Integration role is selecting whether layers snapshots are live, generated from ring-buffered transactions, dump-only, or ProtoVM-derived. Risk comes from mode-dependent timing semantics: flush-triggered generation and bugreport-only behavior are materially different from active tracing.
