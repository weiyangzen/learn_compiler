# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.SettingsPage/settings_page.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.SettingsPage/settings_page.ts`
- Purpose: generic settings browser/editor for all registered settings, grouped by plugin/core and optionally filtered.
- Important symbols/config: uses `SettingsManagerImpl.getAllSettings()`, `groupSettingsByPlugin()`, and `getZodSchemaInfo()` to auto-render booleans, enums, numbers, and strings; unsupported schemas show a non-editable error badge unless a custom `render` is supplied.
- Dependencies/integration/risks: integrates `AppImpl.instance.settings`, plugin-manager “core plugin” classification, fuzzy search, settings reset/reload, and many shared widgets. Risks: generic number/string editors do not show validation feedback beyond browser input behavior; grouping labels all core/undefined plugin settings as `Core`.
