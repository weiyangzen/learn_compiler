# Research: sources/pkg-config/check/dependencies/b_dep_c.pc

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/check/dependencies/b_dep_c.pc`
Purpose: sibling dependency-order fixture where `b_dep_c` also depends on `c_dep`; important fields mirror `a_dep_c` except `Libs: -lb_dep_c`. Dependencies: `c_dep.pc`; integration role is checking stable ordering/dedup when multiple parents share a child. Risks/study notes: useful for comparing sibling ordering behavior.
