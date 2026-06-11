# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph/menu_utils.ts

Source group: `group-007592-07036deb9975`
Grouped report: `Docs/researches/groups/group-007592-07036deb9975_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph/menu_utils.ts`
- Purpose: builds node-add menu items from registry metadata, including category grouping and hotkey glyphs.
- Important symbols: `buildMenuItems`, `getLabelWithHotkey`, `buildCategorizedMenuItems`.
- Dependencies: Mithril, `MenuItem`, `Keycap`, `nodeRegistry`, `NodeDescriptor.category`/`hotkey`.
- Integration role: shared by graph controls and node-local add menus so menu structure stays registry-driven.
- Risks: ordering is registration-order-sensitive; category grouping preserves first-seen order rather than sorting, so registry insertion order affects UI stability.
- Study notes: uncategorized items render directly; categorized items become submenus even if category has a single item.
