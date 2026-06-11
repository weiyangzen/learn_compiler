# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/tab_panel.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/tab_panel.ts`
- Purpose: wraps timeline main content in a drawer panel with persistent and dynamic tabs.
- Important symbols/config: `TabPanelAttrs`, `CurrentSelection` permanent tab, dynamic tabs from `trace.tabs.resolveTabs`, and dropdown menu for non-ephemeral tabs.
- Dependencies/integration: connects timeline page content to `DrawerPanel`, tab manager state (`openTabsUri`, `currentTabUri`, visibility), and popup menu widgets.
- Risks/study notes: missing tabs degrade to “Tab does not exist” rather than throwing. Menu entries are only built from `trace.tabs.tabs` where `isEphemeral === false`.
