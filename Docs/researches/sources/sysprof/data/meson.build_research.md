# Research: sources/sysprof/data/meson.build

Source group: `group-007631-d4d1a96a12cb`
Grouped report: `Docs/researches/groups/group-007631-d4d1a96a12cb_research.md`

## `sources/sysprof/data/meson.build`
- Purpose: drives installation and localization of desktop metadata, MIME info, D-Bus service files, and icons.
- Key symbols/config: gated by `gtk` and `libsysprof`; uses `configure_file()` plus `i18n.merge_file()` for `.metainfo.xml` and `.desktop`; optional `appstreamcli validate` test; generates D-Bus service with configured `bindir`.
- Dependencies/integration: depends on `config_h`, `podir`, `app_id`, and GNOME/Meson i18n helpers; subdir to `icons` only when UI build is enabled.
- Risks/study notes: install-time metadata is feature-gated, so non-GTK or library-only builds intentionally omit desktop integration.
