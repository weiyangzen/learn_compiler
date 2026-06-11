# Research: sources/pkg-config/check/circular-2.pc

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/check/circular-2.pc`
Purpose: second circular dependency fixture; important fields are `Requires: circular-3`, `Libs: -lcirc2`, and its own include directory. Dependencies: `circular-3.pc`; integration role is the middle edge of the 3-cycle. Risks/study notes: useful for studying how cycle detection reports intermediate nodes, not just endpoints.
