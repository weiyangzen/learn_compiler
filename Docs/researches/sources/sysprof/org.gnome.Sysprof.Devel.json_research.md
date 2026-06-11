# Research: sources/sysprof/org.gnome.Sysprof.Devel.json

Source group: `group-007631-d4d1a96a12cb`
Grouped report: `Docs/researches/groups/group-007631-d4d1a96a12cb_research.md`

## `sources/sysprof/org.gnome.Sysprof.Devel.json`
- Purpose: Flatpak manifest for the nightly/development Sysprof app.
- Key symbols/config: app ID `org.gnome.Sysprof.Devel`, GNOME master runtime/SDK, wide permissions (`--filesystem=host`, system bus, PolicyKit, DRI, network), cleanup rules removing static/dev artifacts, and modules for `intltool`, `polkit`, `libpanel`, `libdex`, and `sysprof`.
- Dependencies/integration: drives Flatpak builds with `-Ddevelopment=true`, `-Dgtk=true`, `-Dlibsysprof=true`, `-Dtools=true`, `-Dsysprofd=host`.
- Risks/study notes: permissions are intentionally broad for a profiler but materially expand sandbox escape/host inspection capability; manifest is pinned loosely for some git modules (`branch: main/master`), so reproducibility depends on upstream state.
