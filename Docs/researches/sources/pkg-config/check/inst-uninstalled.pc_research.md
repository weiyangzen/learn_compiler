# Research: sources/pkg-config/check/inst-uninstalled.pc

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/check/inst-uninstalled.pc`
Purpose: “uninstalled” variant fixture; important fields are `prefix=${pc_top_builddir}`, `Version: 2.0.0`, and local build-tree `Libs`/`Cflags`. Dependencies: runtime-provided `pc_top_builddir` variable; integration role is testing `-uninstalled` selection preference over installed packages. Risks/study notes: version intentionally exceeds `inst.pc`.
