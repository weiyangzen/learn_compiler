# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmlal-diagnostics.s

Source group: `group-006715-88f45f5605ff`
Grouped report: `Docs/researches/groups/group-006715-88f45f5605ff_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmlal-diagnostics.s`
Negative tests for `bfmlal` under `+sme2`, focused on the slice-style matrix selector syntax `wN, a:b`, tuple legality, restricted indexed registers (`z0.h..z15.h`), selector register range `[w8,w11]`, selector-slice shape constraints, required `.s` matrix suffix, and lane range `[0,7]`. Its integration role is notable because it validates a different selector grammar than the other files, and the exact diagnostic text for bad `immf:imml` pairs is part of the contract being tested.
