# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.ExtensionServers/styles.scss

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.ExtensionServers/styles.scss`
- Purpose: styles the extension-server settings list, add/edit modal, confirmation state, and error modal.
- Important symbols/config: `.pf-extension-servers-settings*`, `.pf-add-extension-server-modal*`, `.pf-ext-server-errors`; module section is flex-grown to fill remaining modal space.
- Dependencies/integration/risks: coupled to widget class names like `.pf-form__section`, `.pf-empty-state`, `.pf-multiselect-panel`. Risk: selector coupling makes refactors in shared widget markup potentially break layout.
