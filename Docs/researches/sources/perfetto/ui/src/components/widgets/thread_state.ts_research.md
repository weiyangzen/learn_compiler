# Research: sources/perfetto/ui/src/components/widgets/thread_state.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/components/widgets/thread_state.ts`
- Purpose: clickable UI reference for selecting a `thread_state` SQL event.
- Important symbols: `ThreadStateRef` component calls `trace.selection.selectSqlEvent('thread_state', id, ...)`; `threadStateRef()` returns null when `state.thread` is absent.
- Dependencies/integration: uses `Anchor`, selection API, `ThreadState` model, and `Icons.UpdateSelection`.
- Risks/study notes: helper ignores `state.name` and always renders placeholder text when invoked through `threadStateRef`; no context menu or SQL-ref registry hookup is shown here.
