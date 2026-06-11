# Research: sources/perfetto/ui/src/plugins/com.android.AndroidLockContention/lock_owner_details_panel.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidLockContention/lock_owner_details_panel.ts`
- Purpose: rich details panel for owner-track slices, showing affected blocked threads, monitor contention cards, pinning controls, and navigation actions.
- Key symbols: `LockOwnerDetailsPanel`, `ArtContentionsGrid`, `MonitorContentionCard`, `renderLockName()`, `renderStatesTable()`, `renderFunctionsTable()`.
- Dependencies: `AndroidLockContentionEventSource`, plugin state (`highlightedTargetIds`, `pinningManager`, `currentBlockedSlice`), various grid/card/callout widgets, and `translateState()` for thread-state labels.
- Integration role: turns merged owner-scope data into an explorable root-cause UI, including Binder hints and nested-contention callouts.
- Risks/study notes: `load()` fetches merged details and then individually fetches monitor summaries, so large owner groups may be slow; selection toggles mutate plugin sets directly; “Go to culprit” icon on culprit column pins the blocking track instead of selecting it, which is a behavior worth noticing.
