# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/uunpk-diagnostics.s

Source group: `group-006725-58fb550941fc`
Grouped report: `Docs/researches/groups/group-006725-58fb550941fc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/uunpk-diagnostics.s`
Negative test for `uunpk`, aimed at grouped-destination and grouped-source list parsing. It checks invalid destination list lengths/alignment, invalid grouped-source counts, and illegal suffix combinations. This file integrates the unpack instruction with the same vector-list validator used across SME2 but in a distinctive dest-list-plus-source-list shape. Study note: the diagnostics imply legal forms are either dest pair from a single lower-width source register or dest 4-list from a 2-register grouped source.
