# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DebugTracks/index.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DebugTracks/index.ts`
- Purpose: plugin registering commands that turn ad-hoc SQL into debug slice/counter tracks, optionally pivoted by a column.
- Important symbols:
  plugin id `dev.perfetto.DebugTracks`;
  commands `AddDebugSliceTrack`, `AddDebugCounterTrack`, and `WithPivot` variants;
  helpers `getStringFromArgOrPrompt`, `getStringFromArgOrDefault`.
- Dependencies: `addDebugCounterTrack`, `addDebugSliceTrack`, command registry, omnibox prompting, `exists()`.
- Integration role: command-driven diagnostics/debugging hook rather than automatic trace-derived tracks.
- Risks:
  arbitrary SQL is accepted from args/prompt and sent to downstream track builders.
  prompt-cancel behavior is implicit via `undefined` return from omnibox; comments mention exceptions but function body just awaits prompt.
- Study notes: `titleArg` is optional and defaults are hardcoded per track type; pivot commands require both query and pivot column.
