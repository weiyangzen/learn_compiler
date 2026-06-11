# Research: sources/sysprof/src/libsysprof/libsysprof.gresource.xml

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/libsysprof.gresource.xml`
- Purpose: declares the `libsysprof` compiled resource bundle.
- Important symbols/config: installs `categories.txt` at resource path `/org/gnome/libsysprof/categories.txt`.
- Dependencies/integration: consumed by `gnome.compile_resources()` in Meson and loaded at runtime by `sysprof-categories.c`.
- Risks/study notes: resource path is effectively ABI for internal category lookup; mismatches break categorization silently.
