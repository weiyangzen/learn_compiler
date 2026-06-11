# Research: sources/perfetto/src/trace_processor/importers/common/tracks_common.h

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/common/tracks_common.h`
Purpose: shared catalog of commonly reused dimension blueprints, units, and concrete slice/counter blueprints. Notable content includes memory-counter documentation URLs and rich `FnNameBlueprint`/`FnDescriptionBlueprint` lambdas for process memory tracks.
Integration: reduces duplicated schema definitions across importers and standardizes track naming/query shape. Risks/study notes: descriptions are part of user-visible semantics and include `PERFETTO_FATAL` for unknown memory keys; visible `kChromeProcessInstantBlueprint` uses `tracks::Dimensions(...)` where `DimensionBlueprints(...)` appears intended, which looks like a compile/configuration mismatch in this snapshot.
