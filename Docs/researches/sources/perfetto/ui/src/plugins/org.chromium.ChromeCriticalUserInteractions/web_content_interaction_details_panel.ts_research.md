# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeCriticalUserInteractions/web_content_interaction_details_panel.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeCriticalUserInteractions/web_content_interaction_details_panel.ts`
- Purpose: details panel for `chrome_web_content_interactions`.
- Important symbols: `WebContentInteractionPanel`, query selecting `ts`, `dur`, `interaction_type`, `renderer_upid`, and standard tree-based render.
- Dependencies/integration: same trace/query/widget stack as other Chrome interaction panels.
- Risks/study notes: visible bug: `this.data.dur` is assigned `iter.ts` instead of `iter.dur`, so displayed duration will be wrong. File also contains a duplicated copyright/license header.
