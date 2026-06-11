# Research: sources/perfetto/protos/perfetto/trace/android/surfaceflinger_transactions.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/surfaceflinger_transactions.proto`
Purpose: SurfaceFlinger transaction trace and legacy file container. Key symbols: `TransactionTraceFile`, `TransactionTraceEntry`, `TransactionState`, `LayerState`, `DisplayState`, creation/display info structs, many bitmask enums split across `ChangesLsb`/`ChangesMsb`, and nested buffer/window/color structs. Dependencies: imports `surfaceflinger_common.proto` and `graphics/rect.proto`. Integration role: captures layer/display mutations rather than final snapshots, complementing layer traces. Risks/study: `what` is a 64-bit bitmask whose symbolic meaning is partitioned across two enums; several fields are legacy/deprecated, and raw IDs/handles are central to correct interpretation.
