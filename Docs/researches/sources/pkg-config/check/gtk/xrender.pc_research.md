# Research: sources/pkg-config/check/gtk/xrender.pc

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/check/gtk/xrender.pc`
Purpose: Xrender fixture; important fields are `Requires: xproto renderproto >= 0.9 x11`, `Requires.private: x11`, `Libs: -lXrender`. Dependencies: `xproto.pc`, `renderproto.pc`, `x11.pc`; integration role is cairo private dependency. Risks/study notes: same package appears in public and private requirements, which is useful for dedup logic.
