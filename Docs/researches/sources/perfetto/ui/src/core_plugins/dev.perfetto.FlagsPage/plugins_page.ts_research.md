# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.FlagsPage/plugins_page.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.FlagsPage/plugins_page.ts`
- Purpose: searchable/sortable plugin-management page with dependency visualization and enable/disable overrides.
- Important symbols/config: module-level `sortOrder` persists across component instances; constructor precomputes `dependenciesByPluginId` and `dependantsByPluginId`; `renderPluginCard()` surfaces active/load-time/transitively-enabled state and toggles the plugin’s enable flag.
- Dependencies/integration/risks: depends on `AppImpl.instance.plugins`, `PluginWrapper`, `FuzzyFinder`, and settings-style widgets. Risks: dependency maps are built once in the constructor and assume plugin graph stability; toggle behavior uses override/reset semantics rather than directly setting absolute desired state on every click.
