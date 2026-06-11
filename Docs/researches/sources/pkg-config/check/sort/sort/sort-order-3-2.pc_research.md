# Research: sources/pkg-config/check/sort/sort/sort-order-3-2.pc

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/check/sort/sort/sort-order-3-2.pc`
Purpose: deepest sort-order fixture with two dependencies `sort-order-2-2 sort-order-1-2`; important fields expose repeated transitive access to `1-2`. Dependencies: `sort-order-2-2.pc`, `sort-order-1-2.pc`; integration role is the most interesting sort/dedup case in this family. Risks/study notes: directly probes whether direct requirements outrank already-reachable transitive ones.
