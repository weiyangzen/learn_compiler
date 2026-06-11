# Research: sources/sysprof/src/sysprof/sysprof-color-iter.c

Source group: `group-007639-4163278b1f5e`
Grouped report: `Docs/researches/groups/group-007639-4163278b1f5e_research.md`

## `sources/sysprof/src/sysprof/sysprof-color-iter.c`
Implements one-time initialization of a 14-color palette and cyclic iteration over it. Important configuration is the hard-coded hex palette and `g_once_init_enter/leave` guarded static storage. Dependencies are GLib and GDK RGBA parsing. Risk: palette is process-global and immutable; callers get repetition after 14 series/items.
