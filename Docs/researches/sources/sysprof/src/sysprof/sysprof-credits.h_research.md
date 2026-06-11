# Research: sources/sysprof/src/sysprof/sysprof-credits.h

Source group: `group-007639-4163278b1f5e`
Grouped report: `Docs/researches/groups/group-007639-4163278b1f5e_research.md`

## `sources/sysprof/src/sysprof/sysprof-credits.h`
Header-only static author/artist string tables. It depends only on GLib macros and exposes data through translation-unit-local `static const gchar *` arrays. Integration role is metadata for about dialogs or similar UI. Risk: because arrays are `static` in a header, each including C file gets its own copy.
