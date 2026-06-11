# Research: sources/perfetto/ui/src/frontend/side_panel.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/side_panel.ts`
- Purpose: wraps page content with an optional resizable side panel showing registered tabs.
- Key symbols/config: `SidePanelContainer()`, `DEFAULT_WIDTH_PX = 400`, `MIN_WIDTH_PX = 200`, `SplitPanel`, `Tabs`.
- Dependencies/integration: reads `SidePanelManagerImpl.registeredTabs/currentTabUri/visible`, emits `showTab()` on tab changes, stores width in component closure.
- Risks/study notes: width is ephemeral UI state, not persisted; hidden when no tabs or manager invisible; uses `controlledPanel: 'second'` so resize semantics are delegated to `SplitPanel`.
