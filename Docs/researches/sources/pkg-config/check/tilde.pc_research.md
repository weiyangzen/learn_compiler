# Research: sources/pkg-config/check/tilde.pc

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/check/tilde.pc`
Purpose: fixture for literal `~` handling; important fields are `Libs: -L~` and `Cflags: -I~`. Dependencies: none; integration role is checking whether pkg-config expands or preserves tilde-like tokens. Risks/study notes: shell expansion must not happen during parsing itself.
