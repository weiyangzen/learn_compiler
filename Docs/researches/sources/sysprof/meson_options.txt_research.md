# Research: sources/sysprof/meson_options.txt

Source group: `group-007631-d4d1a96a12cb`
Grouped report: `Docs/researches/groups/group-007631-d4d1a96a12cb_research.md`

## `sources/sysprof/meson_options.txt`
- Purpose: defines build-time feature/options surface.
- Key symbols/config: booleans for `development`, `gtk`, `install-static`, `help`, `libsysprof`, `tools`, `tests`, `examples`, `docs`; features for `polkit-agent`, `debuginfod`, `introspection`; combo `sysprofd` with `host|bundled|none`.
- Dependencies/integration: consumed heavily by the top-level Meson logic and the Flatpak manifest.
- Risks/study notes: `gtk`/`libsysprof`/`sysprofd` are the highest-impact toggles because they alter install artifacts and daemon/UI behavior.
