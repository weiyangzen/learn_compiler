# Research: sources/pkg-config/check/flag-dup-1.pc

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/check/flag-dup-1.pc`
Purpose: duplicate-flag stripping fixture with a mix of `-L`, `-l`, linker-group, and `-Xlinker` forms; important fields are `Libs` including `-Wl,--whole-archive ... -Xlinker -R`, plus `Cflags: -I... -DPATH1 -DFOO`. Dependencies: none; integration role is the base input for duplicate-collapse tests. Risks/study notes: `--Wl,--no-whole-archive` looks intentionally odd and is useful for parser/token-boundary tests.
