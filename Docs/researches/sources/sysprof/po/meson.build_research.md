# Research: sources/sysprof/po/meson.build

Source group: `group-007631-d4d1a96a12cb`
Grouped report: `Docs/researches/groups/group-007631-d4d1a96a12cb_research.md`

## `sources/sysprof/po/meson.build`
- Purpose: wires gettext catalogs into the build.
- Key symbols/config: installs a `sysprof-workaround` non-installing domain first, then real `sysprof` translations only if `libsysprof` is enabled.
- Dependencies/integration: references a GNOME infrastructure issue in comment; depends on Meson `i18n`.
- Risks/study notes: conditional translation install means some stripped-down builds intentionally avoid locale payloads.
