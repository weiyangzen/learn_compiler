# Research: sources/pkg-config/check/requires-version-3.pc

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/check/requires-version-3.pc`
Purpose: version-comparison fixture mixing `<=`, `<`, and private `!=`; important fields are `Requires: public-dep <= 1.0.0 simple < 999` and `Requires.private: private-dep != 4.0`. Dependencies: `public-dep.pc`, `simple.pc`, `private-dep.pc`; integration role is the complement of the previous version test. Risks/study notes: useful for confirming each comparator branch, not just positive comparisons.
