# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/timeline_toolbar.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/timeline_toolbar.ts`
- Purpose: toolbar for workspace operations, track expansion/collapse, pin cleanup, filtering, area-selection bulk actions, and workspace management.
- Important symbols/config: `TimelineToolbar`, track-filter popup, workspace menu, bulk area-selection menu, `copySelectedToWorkspace`, and `renderBulkSettingsMenu`.
- Dependencies/integration: touches many trace subsystems: workspaces, track filters, omnibox prompts, selection state, renderer-provided track settings, and menu/popup widgets.
- Risks/study notes: filter updates mutate shared filter state directly. Bulk settings only appear when all selected tracks expose the same setting descriptor. Copy-to-workspace clones nodes from the current workspace tree, not renderer instances.
