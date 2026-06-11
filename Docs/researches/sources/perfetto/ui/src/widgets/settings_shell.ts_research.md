# Research: sources/perfetto/ui/src/widgets/settings_shell.ts

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/settings_shell.ts`
- Purpose: provides a scrollable settings page scaffold and a reusable settings-card component with linkability/focus behavior.
- Key symbols: `SettingsShellAttrs {title, stickyHeaderContent}`; `SettingsCardAttrs` adds `id`, `controls`, `focused`, `description`, `accent`, `linkHref`.
- Dependencies/integration: uses `IntersectionObserver` to toggle sticky-header shadow, `Card`, `Anchor`, `classForIntent`, `childrenValid`, `assertExists`.
- Risks/study notes: `SettingsCard` scrolls into view on focus transitions; `SettingsShell` assumes `.pf-settings-shell__title` and header exist for observer setup; link anchor is always rendered when `linkHref` is provided, hidden until hover by CSS.
