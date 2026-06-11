# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/stnt1d.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/stnt1d.s`
Purpose: positive coverage for `stnt1d` syntax/encoding with optional scalar offset register and braced/unbraced forms. Integration role is the same MC round trip as `stnt1b`, with the notable `requires: sve2` gating.
