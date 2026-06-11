# Research: sources/sysprof/src/sysprof/sysprof-files-section.c

Source group: `group-007639-4163278b1f5e`
Grouped report: `Docs/researches/groups/group-007639-4163278b1f5e_research.md`

## `sources/sysprof/src/sysprof/sysprof-files-section.c`
Files section showing captured files in a `GtkColumnView`, with activation opening textual file contents in a transient Adwaita window. Key logic is `activate_cb()`, which validates UTF-8 before populating a read-only monospace `GtkTextView`, and `format_size()` for display. Dependencies are Adwaita windowing widgets, Sysprof document file objects, and time-label utilities. Risks: binary/non-UTF8 files are silently ignored, and only the prefix up to invalid UTF-8 is displayed if corruption appears after the first byte.
