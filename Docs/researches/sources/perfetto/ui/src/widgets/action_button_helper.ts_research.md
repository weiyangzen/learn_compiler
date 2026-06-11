# Research: sources/perfetto/ui/src/widgets/action_button_helper.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/action_button_helper.ts`
- Purpose: tiny state machine for async action buttons with delayed loading state and temporary success state.
- Key symbols: `ActionState`, private `_state`, `execute(action)`; timers defer transition to `'working'` and reset `'done'` back to `'idle'`, with explicit `m.redraw()` calls.
- Dependencies/integration: only depends on Mithril redraw; reused by copy/download button widgets.
- Risks/study: no `try/finally` or error handling, so rejected actions can leave state/timers inconsistent and never reach `'done'`/`'idle'`.
