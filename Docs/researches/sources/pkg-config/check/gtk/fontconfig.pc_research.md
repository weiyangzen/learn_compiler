# Research: sources/pkg-config/check/gtk/fontconfig.pc

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/check/gtk/fontconfig.pc`
Purpose: realistic fontconfig metadata fixture; important fields are `Libs: -lfontconfig`, `Libs.private: -lexpat -lfreetype`, and generic include dir. Dependencies: private linkage only; integration role is one of cairo/pango transitive dependencies. Risks/study notes: private libs are the interesting part here, not `Requires`.
