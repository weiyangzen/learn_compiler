# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fcvt.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fcvt.s`
Positive encoding tests for `fcvt zN.h, {zM.s, zM+1.s}` under `+sme2`. It covers a few register combinations, checks exact bytes, canonical brace formatting, feature rejection, and unknown decode without SME2. Integration role is narrow but important because conversion instructions often share matcher fragments. Study note: the small operand matrix suggests the main thing being tested is opcode selection, not broad operand combinatorics.
