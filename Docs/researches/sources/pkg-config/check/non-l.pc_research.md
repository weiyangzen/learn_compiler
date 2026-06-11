# Research: sources/pkg-config/check/non-l.pc

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/check/non-l.pc`
Purpose: parent fixture for non-`-l` ordering tests; important fields are `Requires: non-l-required`, `Libs: /non-l.a`, and include flags. Dependencies: `non-l-required.pc`; integration role is checking how raw archive paths interleave with transitive flags. Risks/study notes: absolute libs bypass normal `-l` sorting logic.
