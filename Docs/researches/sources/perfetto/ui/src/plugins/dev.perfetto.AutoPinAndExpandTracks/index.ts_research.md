# Research: sources/perfetto/ui/src/plugins/dev.perfetto.AutoPinAndExpandTracks/index.ts

Source group: `group-007588-28bca60b7048`
Grouped report: `Docs/researches/groups/group-007588-28bca60b7048_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.AutoPinAndExpandTracks/index.ts`
- Purpose: plugin for saving/restoring pinned tracks, named pinned-track sets, import/export, and URL-param-driven auto expansion/pinning on startup.
- Important symbols: `PLUGIN_ID`, storage keys, URL params, zod schemas for persisted/imported track sets, and core methods `processUrlParameters`, `restoreTracks`, `calculateSimilarityScore`, `toSavedTrack`.
- Dependencies/integration: hooks into app activation (`onActivate`) to parse route args and install a hidden file input; registers multiple trace commands; uses `TrackNode`, `Track`, omnibox prompts, localStorage, and track pin/expand APIs.
- Behavior: saved track identity is fuzzy, based on track/group names, plugin ID, track kinds, and main-thread status; import/export serializes named sets as JSON.
- Risks: URL parameters are treated as raw regex prefixes via `new RegExp('^' + prefix)`, so special characters are not escaped; restore matching is heuristic and may pin the wrong track when names are similar; import uses `alert`/`JSON.parse` directly and trusts browser DOM availability.
- Study notes: `removeNumbers` is the main cross-trace fallback, allowing PID-insensitive matching of process-like group names.
