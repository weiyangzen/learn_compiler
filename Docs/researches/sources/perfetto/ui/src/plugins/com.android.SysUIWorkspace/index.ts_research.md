# Research: sources/perfetto/ui/src/plugins/com.android.SysUIWorkspace/index.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.android.SysUIWorkspace/index.ts`
Purpose: builds an opinionated System UI workspace by cloning selected process tracks into a new workspace. Key symbols: `ProcessWorkspaceFactory`, `TRACKS_TO_COPY`, `pinMainThread()`, `pinFirstRenderThread()`, `pinUiThreads()`, `createGroups()`, and `getProcessInfo()`. Dependencies/integration: relies on track descriptor tags (`upid`, `utid`), `thread_or_process_slice`, `TrackNode`, and workspace APIs. Risks/study notes: “main thread” detection compares `utid` to `upid`, which is a strong assumption; grouping by `group##track` is purely name-convention-based; SQL interpolates process names directly.
