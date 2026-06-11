# Research: sources/pkg-config/check/dependencies/a_dep_c.pc

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/check/dependencies/a_dep_c.pc`
Purpose: dependency-order fixture where `a_dep_c` depends on `c_dep`; important fields are `Libs: -la_dep_c` and `Requires: c_dep`. Dependencies: `c_dep.pc`; integration role is one simple branch in the dependency ordering tests. Risks/study notes: shares the same prefix/lib/include paths as sibling fixtures so only graph shape differs.
