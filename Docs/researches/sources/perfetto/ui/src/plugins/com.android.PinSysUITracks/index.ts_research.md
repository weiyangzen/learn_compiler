# Research: sources/perfetto/ui/src/plugins/com.android.PinSysUITracks/index.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.android.PinSysUITracks/index.ts`
Purpose: registers a command that pins System UI-related tracks in the current workspace. Key symbols: `TRACKS_TO_PIN`, `SYSTEM_UI_PROCESS`, and the `upid` lookup query against `android.process_metadata`. Dependencies/integration: relies on workspace track URIs having `/process_${upid}` prefixes and on track names matching hardcoded prefixes. Risks/study notes: matching is intentionally loose (`ndroid.systemui`, `Transition:`, etc.); if URI formats or track naming conventions change, the command breaks silently.
