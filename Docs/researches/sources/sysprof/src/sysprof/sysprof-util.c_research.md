# Research: sources/sysprof/src/sysprof/sysprof-util.c

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprof/sysprof-util.c`
- Purpose: small UI/application utility helpers.
- Important symbols/configuration: `_gtk_widget_hide_with_fade()` animates opacity to zero over ~1 second using a tick callback; `_get_default_state_file()` builds `$XDG_DATA_HOME/<APP_ID_S>/recording-template.json`.
- Dependencies/integration: depends on GTK frame clocks/tick callbacks and GLib path helpers; likely used during document loading and recording-template persistence.
- Risks/study notes: repeated fade calls can stack multiple tick callbacks on the same widget; default-state path depends on `APP_ID_S` from build config.
