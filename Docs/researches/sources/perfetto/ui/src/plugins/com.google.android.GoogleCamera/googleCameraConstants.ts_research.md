# Research: sources/perfetto/ui/src/plugins/com.google.android.GoogleCamera/googleCameraConstants.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.google.android.GoogleCamera/googleCameraConstants.ts`
Purpose: shared constant track-name patterns for the Google Camera plugin. Key symbols: `MAIN_THREAD_TRACK` and `STARTUP_RELATED_TRACKS`. Dependencies/integration: imported by the main plugin to pin relevant tracks. Risks/study notes: values are used with `String.match()`, so they behave as regex/string patterns rather than exact canonical names.
