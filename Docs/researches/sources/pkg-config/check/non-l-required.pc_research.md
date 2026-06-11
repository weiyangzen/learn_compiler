# Research: sources/pkg-config/check/non-l-required.pc

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/check/non-l-required.pc`
Purpose: fixture for ordering of non-`-l` library flags and cflags; important fields are `Libs: /non-l-required.a -pthread` and `Cflags: -I/non-l-required/include`. Dependencies: none; integration role is a required package for `non-l.pc`. Risks/study notes: absolute archive path and `-pthread` probe tokenization/order rules.
