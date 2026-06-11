# Research: sources/perfetto/ui/src/plugins/com.google.YouTubeTrace/index.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.google.YouTubeTrace/index.ts`
Purpose: registers commands that pin YouTube-specific jank debug tracks after loading internal modules. Key symbols: `tryIncludeCommonModule()`, `pinDebugTrack()`, and two command callbacks for main-thread vs all-threads queries. Dependencies/integration: depends on three `google3.video.youtube...perfetto_module.*` includes and the existing `dev.perfetto.AddDebugSliceTrack` command. Risks/study notes: module-load failures are swallowed as `false`; command behavior is tightly coupled to internal SQL modules and an external command ID.
