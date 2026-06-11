# Research: sources/perfetto/src/trace_processor/importers/common/track_compressor.cc

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/track_compressor.cc`
Implements track multiplexing to reduce track explosion by reusing per-track-set lanes. Core mechanics: `BeginInternal`/`EndInternal` manage cookie-based nest counts, `ScopedInternal` reuses tracks whose timestamp lane is free, `GetOrCreateTrackForCookie` either finds an existing cookie lane, adopts an idle one, or allocates a new lane, and `InternLegacyAsyncTrack` builds special Chrome-style async tracks with provenance args and optional process scoping/name translation. Dependencies include `TrackTracker`, `ProcessTrackTranslationTable`, track blueprints, and `ArgsTracker`. Risks: correctness depends on caller-provided cookies/timestamps and on matching legacy async semantics, especially saturating unnestable behavior.
