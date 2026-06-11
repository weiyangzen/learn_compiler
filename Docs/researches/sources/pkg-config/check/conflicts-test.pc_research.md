# Research: sources/pkg-config/check/conflicts-test.pc

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/check/conflicts-test.pc`
Purpose: fixture for `Conflicts` parsing and resolution; important fields are `Requires: public-dep` and `Conflicts: simple`. Dependencies: `public-dep.pc` and `simple.pc`; integration role is validating negative dependency compatibility rules. Risks/study notes: blank trailing lines are harmless but useful when checking parser tolerance.
