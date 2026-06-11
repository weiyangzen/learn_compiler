# Research: sources/sysprof/data/org.gnome.Sysprof.metainfo.xml.in.in

Source group: `group-007631-d4d1a96a12cb`
Grouped report: `Docs/researches/groups/group-007631-d4d1a96a12cb_research.md`

## `sources/sysprof/data/org.gnome.Sysprof.metainfo.xml.in.in`
- Purpose: AppStream metadata template for software centers and GNOME app discovery.
- Key symbols/config: embeds `@APP_ID@`, keywords, URLs, provided binaries and D-Bus names, screenshot URL, and a visible release entry `50.0` dated `2026-03-16`.
- Dependencies/integration: configured and translated in `data/meson.build`; validated with `appstreamcli` when available.
- Risks/study notes: release metadata lags the top-level Meson project version (`51.alpha`), so packaging/version skew is already visible in-source.
