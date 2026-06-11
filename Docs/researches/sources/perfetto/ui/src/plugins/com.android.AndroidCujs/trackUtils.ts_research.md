# Research: sources/perfetto/ui/src/plugins/com.android.AndroidCujs/trackUtils.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidCujs/trackUtils.ts`
- Purpose: tiny helper to focus the UI on a SQL slice selection.
- Key symbols: `focusOnSlice(ctx, sqlSliceId)`.
- Dependencies/integration: delegates to `ctx.selection.selectSqlEvent('slice', ...)`.
- Risks/study notes: despite the comment mentioning adding to current selection and scrolling to track, implementation just calls the centralized selection API.
