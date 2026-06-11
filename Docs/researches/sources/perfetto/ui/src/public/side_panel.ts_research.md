# Research: sources/perfetto/ui/src/public/side_panel.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/public/side_panel.ts`
- Purpose: experimental API for a global right-side panel with plugin-registered tabs.
- Important symbols: `SidePanelTabDescriptor`, `SidePanelManager.registerTab`, `showTab`.
- Integration role: trace/app code can add persistent auxiliary UI without reusing the main tab system.
- Risk/study note: explicitly marked experimental; plugin consumers should expect breakage.
