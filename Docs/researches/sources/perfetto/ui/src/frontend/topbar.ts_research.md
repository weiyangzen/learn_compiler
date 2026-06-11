# Research: sources/perfetto/ui/src/frontend/topbar.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/topbar.ts`
- Purpose: renders topbar with omnibox, trace error icon/popup, and side-panel toggle.
- Key symbols: `TraceErrorIcon`, `renderSidePanelToggle()`, `Topbar`.
- Dependencies/integration: reads `AppImpl.instance.omnibox`, trace import/loading error counts, `Router.navigate('#!/info')`, `sidePanel` manager state.
- Risks/study notes: trace error popup auto-opens once until dismissed; side-panel toggle mutates manager visibility/current tab directly; topbar layout reacts to main sidebar visibility via CSS class.
