# Research: sources/pkg-config/check/missing-requires.pc

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/check/missing-requires.pc`
Purpose: missing-public-dependency fixture; important fields are `Requires: pkg-non-existent-dep`, `Libs`/`Cflags`, and `foodir: bar`. Dependencies: intentionally absent package; integration role is validating failure/warning behavior for unresolved public requirements. Risks/study notes: contrasts directly with `missing-requires-private.pc`.
