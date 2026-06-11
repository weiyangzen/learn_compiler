# Research: sources/pkg-config/check/pkgconfig/prefixdef.pc

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/check/pkgconfig/prefixdef.pc`
Purpose: relocation fixture using `${prefix}`-derived paths; important fields are `prefix=/reloc`, `exec_prefix=${prefix}`, `libdir`, `includedir`. Dependencies: none; integration role is the canonical test for runtime prefix redefinition. Risks/study notes: compare with the expanded variant to see where rewrite stops working.
