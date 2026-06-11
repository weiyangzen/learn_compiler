# Research: sources/pkg-config/check/sort-order-1-3.pc

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/check/sort-order-1-3.pc`
Purpose: sort-order fixture that depends on `sort-order-2-3`; important fields are `Requires: sort-order-2-3` plus `-Wl,-O1`/`-DPATH1`. Dependencies: `sort/sort-order-2-3.pc`; integration role is top node of the `1-3 -> 2-3 -> 3-3` chain. Risks/study notes: tests multi-directory lookup and flag ordering.
