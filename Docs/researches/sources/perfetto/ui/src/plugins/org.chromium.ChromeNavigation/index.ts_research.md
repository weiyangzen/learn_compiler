# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeNavigation/index.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeNavigation/index.ts`
- Purpose: utility plugin for Chromium navigation traces, providing commands to pin relevant tracks and build a focused workspace.
- Important symbols/config: regex arrays `PIN_TRACK_NAME_PATTERNS` and `INTERESTING_TRACKS_NAME_PATTERNS`, workspace name `Chrome Navigations`, commands `org.chromium.PinNavigationTracks` and `org.chromium.CreateWorkspaceWithTracks`.
- Dependencies/integration: uses `Trace.commands`, `TrackNode.clone()`, `currentWorkspace.flatTracks`, and workspace APIs.
- Risks/study notes: regexes are broad (`WebContentsImpl*`, `Navigation.*`) and may overmatch. Workspace creation preserves ancestors via recursive `visit()`, which is the key behavior to study.
