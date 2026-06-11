# Research: sources/sysprof/meson.build

Source group: `group-007631-d4d1a96a12cb`
Grouped report: `Docs/researches/groups/group-007631-d4d1a96a12cb_research.md`

## `sources/sysprof/meson.build`
- Purpose: top-level project configuration for Sysprof, including feature gating, dependency discovery, compiler/linker hardening, generated config, and subdir orchestration.
- Key symbols/config: project version `51.alpha`; shared SONAME major `6`; capture API version `4`; `app_id` switches on `development`; options derive `need_glib`, `need_gtk`, `need_libsysprof`; extensive `config_h` feature probes; C warnings/hardening flags; hidden/default symbol export logic.
- Dependencies/integration: imports `gnome`, `pkgconfig`, `i18n`; resolves GLib/GIO/GTK/systemd/debuginfod/polkit/libunwind deps; conditionally enters `contrib`, `src`, `data`, `po`, `help`, `examples`, `doc`; runs post-install icon/desktop cache updates.
- Risks/study notes: feature matrix is central to understanding what gets built; release builds add aggressive hardening and disable some GLib assertions, while capture/static consumers depend on this file for generated `config.h` and visibility macros.
