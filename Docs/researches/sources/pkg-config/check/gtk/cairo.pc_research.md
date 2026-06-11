# Research: sources/pkg-config/check/gtk/cairo.pc

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/check/gtk/cairo.pc`
Purpose: fixture for cairo with substantial private deps; important fields are long `Requires.private` list, `Libs: -lcairo`, and duplicated `Libs.private: -lz -lz`. Dependencies: multiple GTK/X11/font packages; integration role is testing `Requires.private` and duplicate private libs. Risks/study notes: useful for static-vs-shared behavior and duplicate suppression.
