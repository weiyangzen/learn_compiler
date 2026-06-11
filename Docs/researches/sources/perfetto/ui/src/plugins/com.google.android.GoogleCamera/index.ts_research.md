# Research: sources/perfetto/ui/src/plugins/com.google.android.GoogleCamera/index.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.google.android.GoogleCamera/index.ts`
Purpose: provides commands to pin Google Camera startup tracks and add camera-memory debug counters. Key symbols: `loadGCAStartupView()`, `pinTracks()`, and `addGoogleCameraMemoryTracks()`. Dependencies/integration: uses `googleCameraConstants`, `ctx.omnibox.prompt`, `addDebugCounterTrack`, and the `pixel.camera` stdlib module. Risks/study notes: `pinTracks()` uses regex-style `match()` against user input and constants; repeated memory-track commands can add duplicate debug tracks.
