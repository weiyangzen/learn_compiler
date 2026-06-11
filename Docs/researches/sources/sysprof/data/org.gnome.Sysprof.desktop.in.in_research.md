# Research: sources/sysprof/data/org.gnome.Sysprof.desktop.in.in

Source group: `group-007631-d4d1a96a12cb`
Grouped report: `Docs/researches/groups/group-007631-d4d1a96a12cb_research.md`

## `sources/sysprof/data/org.gnome.Sysprof.desktop.in.in`
- Purpose: desktop launcher template for the Sysprof GUI.
- Key symbols/config: `Exec=sysprof %u`, `TryExec=sysprof`, `Icon=@APP_ID@`, `DBusActivatable=true`, MIME handler `application/x-sysprof-capture`, and a `new-window` action using `sysprof --greeter`.
- Dependencies/integration: translated/merged during Meson build and must match installed icon name and D-Bus app ID.
- Risks/study notes: `%u` implies URI/file-style activation expectations; the action command bypasses `%u` handling and always opens the greeter.
