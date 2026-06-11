# Research: sources/pkg-config/check/gtk/gmodule-no-export-2.0.pc

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/check/gtk/gmodule-no-export-2.0.pc`
Purpose: GModule fixture for non-export variant; important fields are `gmodule_supported=true`, `Requires: glib-2.0`, `Libs: -lgmodule-2.0 -pthread -lrt`, `Libs.private: -ldl`, `Cflags: -pthread`. Dependencies: `glib-2.0.pc`; integration role is testing thread flags and private `dl` linkage. Risks/study notes: mixes compile and link pthread flags explicitly.
