# Research: sources/pkg-config/check/missing-requires-private.pc

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/check/missing-requires-private.pc`
Purpose: missing-private-dependency fixture; important fields are `Requires.private: pkg-non-existent-private-dep`, explicit `Libs`/`Cflags`, and extra variable `foodir: bar`. Dependencies: intentionally absent package; integration role is testing that private missing deps are handled differently from public ones. Risks/study notes: custom variable ensures parser continues after the missing reference.
