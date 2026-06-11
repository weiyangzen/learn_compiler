# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.SettingsPage/index.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.SettingsPage/index.ts`
- Purpose: registers the main `/settings` page, sidebar entry, and `Open Settings` command.
- Important symbols/config: sidebar sort order `1`; command id `dev.perfetto.OpenSettings` navigates to `#!/settings`.
- Dependencies/integration/risks: small app-level routing wrapper around `SettingsPage`; no trace-specific behavior.
