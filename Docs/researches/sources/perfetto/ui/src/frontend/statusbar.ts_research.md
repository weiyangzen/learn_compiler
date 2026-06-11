# Research: sources/perfetto/ui/src/frontend/statusbar.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/statusbar.ts`
- Purpose: renders persistent bottom status bar with optional task tracker and trace-supplied status items.
- Key symbols: `SHOW_TASK_TRACKER_FLAG`, `renderStatusBar(app)`, popup wrapping for items with `popupContent`.
- Dependencies/integration: consumes `app.trace?.statusbar.statusBarItems`, `TaskStatus`, `Button`, `Popup`.
- Risks/study notes: item rendering is trace-defined, so shape/behavior is externally extensible; task tracker visibility is feature-flagged.
