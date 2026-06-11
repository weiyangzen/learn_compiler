# Research: sources/sysprof/src/sysprof/sysprof-css.c

Source group: `group-007639-4163278b1f5e`
Grouped report: `Docs/researches/groups/group-007639-4163278b1f5e_research.md`

## `sources/sysprof/src/sysprof/sysprof-css.c`
Implements one-time loading of `/org/gnome/sysprof/style.css` into a global `GtkCssProvider`, registering resources first. Dependencies are GResource-backed Sysprof assets and GTK display style providers. Integration role: ensures custom CSS names used by chart/layer widgets resolve at runtime. Risk: not thread-safe beyond simple static check and assumes `gdk_display_get_default()` is valid when first called.
