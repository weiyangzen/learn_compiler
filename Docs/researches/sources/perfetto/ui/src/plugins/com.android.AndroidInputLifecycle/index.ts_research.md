# Research: sources/perfetto/ui/src/plugins/com.android.AndroidInputLifecycle/index.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidInputLifecycle/index.ts`
- Purpose: plugin entrypoint for an “Android Input Lifecycle” tab plus related-event arrows linking stages from input read through frame production.
- Key symbols: `AndroidInputLifecyclePlugin`, `visibleRowIds`, `lastAppliedEventId`, `useRowState()`, `applyInitialSelection()`, `getConnections()`, `toggleVisibility()`, `toggleAllVisibility()`.
- Dependencies: loads `android.input` trace-processor module; consumes `AndroidInputEventSource`; registers `RelatedEventsOverlay`, an ephemeral tab backed by `AndroidInputLifecycleTab`, and a command `Android: View Input Lifecycle`.
- Integration role: selection-driven UI. It only reacts to `track_event` selections on tracks tagged with `SLICE_TRACK_KIND`, then asks the source for `InputChainRow[]` and emits `ArrowConnection[]` between adjacent navigation targets.
- Risks/study notes: overlay recomputation depends on current selection and `QuerySlot` caching inside the source; non-slice selections silently yield empty state; `applyInitialSelection` only auto-expands the first row containing the selected event id and resets on tab hide.
