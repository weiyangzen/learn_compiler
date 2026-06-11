# Research: sources/perfetto/ui/src/base/source_map_utils.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/source_map_utils.ts`
Purpose: synchronous embedded-source-map lookup and stack-frame remapping for bundled JS. Important symbols: `decodeVLQ`, `preprocessSourceMap`, `findOriginalPosition`, `mapStackTraceWithMinifiedSourceMap`, per-bundle cache, and `self.__SOURCEMAPS` registry probing. Dependencies/integration: depends on `ErrorStackEntry` shape from logging and on source-map VLQ/mappings format; intended for better browser/worker error reports. Risks/study notes: only embedded source maps are supported here, filename matching is heuristic (`endsWith`), and invalid VLQ chars are handled leniently.
