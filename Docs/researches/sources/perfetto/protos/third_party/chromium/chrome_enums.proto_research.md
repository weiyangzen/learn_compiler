# Research: sources/perfetto/protos/third_party/chromium/chrome_enums.proto

Source group: `group-007478-1fe7014f81c1`
Grouped report: `Docs/researches/groups/group-007478-1fe7014f81c1_research.md`

## `sources/perfetto/protos/third_party/chromium/chrome_enums.proto`
- Purpose: standalone Chromium enum catalog for typed trace payloads.
- Important symbols: `ProcessType` and `ThreadType`, both mapped to Chromium-specific runtime categories rather than generic Perfetto process/thread labels.
- ABI/schema details: `proto2`, package `perfetto.protos.chrome_enums`; enum values are explicit and dense enough that renumbering would be a breaking change.
- Dependencies: none in-file; designed to be imported by wrapper/descriptor generation and by code that wants shared enum definitions.
- Integration role: keeps large shared enums separate from `chrome_track_event.proto`, reducing churn in the main extension proto and allowing descriptor generation to include both files.
- Risks: comment notes C++ protobuf enum names flatten into the containing namespace, so name collisions are a practical codegen concern.
- Study note: this file is source-listed separately, but the descriptor is rooted through the import wrapper rather than generated directly from both files.
