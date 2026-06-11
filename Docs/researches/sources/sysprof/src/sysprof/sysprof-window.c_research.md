# Research: sources/sysprof/src/sysprof/sysprof-window.c

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprof/sysprof-window.c`
- Purpose: main Sysprof application window, handling document/session lifecycle, async capture loading, zoom/seek/save actions, and template-based UI composition.
- Important symbols/configuration: `SysprofWindow` holds `document`, `loader`, `session`, split-view/sidebar widgets, progress bar, and title; installs properties `document`, `loader`, `is-loaded`, `session`; actions include `win.open-capture`, `win.save-capture`, `session.zoom-*`, `session.seek-*`.
- Dependencies/integration: integrates with `SysprofDocument`, `SysprofDocumentLoader`, `SysprofSession`, recording templates, many section widgets, GTK `GtkFileDialog`, Adwaita split views, and resource template `/org/gnome/sysprof/sysprof-window.ui`.
- Risks/study notes: `sysprof_window_set_document()` asserts one-shot document/session initialization, so document replacement is unsupported; loading path binds loader fraction/message into UI then clears loader on completion; callgraph session options are surfaced as `GPropertyAction`s; error dialogs use deprecated `AdwMessageDialog` APIs behind ignore pragmas.
