# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeCriticalUserInteractions/index.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeCriticalUserInteractions/index.ts`
- Purpose: plugin entrypoint for Chrome critical user interaction tracks.
- Important symbols: static `id = 'org.chromium.CriticalUserInteraction'`, `onTraceLoad()`, `include perfetto module chrome.interactions`, command `AddInteractionTrack`, track URI `/critical_user_interactions`.
- Dependencies/integration: registers a command, a `TrackNode`, and a track renderer from `createCriticalUserInteractionTrack`.
- Risks/study notes: track is added on demand rather than automatically. Plugin ID string omits `Chrome` while directory name includes it; worth remembering when tracing command/registry references.
