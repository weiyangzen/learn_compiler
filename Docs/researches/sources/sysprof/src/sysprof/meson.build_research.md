# Research: sources/sysprof/src/sysprof/meson.build

Source group: `group-007638-49260108afa0`
Grouped report: `Docs/researches/groups/group-007638-49260108afa0_research.md`

## `sources/sysprof/src/sysprof/meson.build`
- Purpose: Meson definition for the main GUI executable and embedded resources.
- Important configuration:
  - very large `sysprof_sources` list covering sections, charts, models, widgets, and application code.
  - `gnome.compile_resources()` compiles `sysprof.gresource.xml` from `resources/` into `sysprof-resources`.
  - links GTK4, libadwaita, libpanel, local tree/sysprof static deps, and optional `libm`.
- Integration role: central build manifest for the application frontend.
- Risks: static source list is long and easy to drift from actual files; dependency versions set ABI/UI baseline (`libadwaita >= 1.8.0`, `libpanel >= 1.4`).
- Study notes: this file reveals the GUI is broad and componentized, but not how those components behave.
