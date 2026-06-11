# Research: sources/perfetto/protos/perfetto/config/android/surfaceflinger_transactions_config.proto

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/android/surfaceflinger_transactions_config.proto`
Defines `SurfaceFlingerTransactionsConfig` for `android.surfaceflinger.transactions`. Only configuration is `Mode`, switching between `MODE_CONTINUOUS` ring-buffer flushes and `MODE_ACTIVE` live transaction recording. Integration role is choosing between lower-overhead buffered history and full active stream capture. Risk is missing intermediate transactions in continuous mode if buffer history is insufficient.
