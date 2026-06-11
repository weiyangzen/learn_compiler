# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/ld1b.s

Source group: `group-006718-d5869322afa6`
Grouped report: `Docs/researches/groups/group-006718-d5869322afa6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/ld1b.s`
This is a positive encoding matrix for SME2 `ld1b` multi-vector loads, covering 2-register and 4-register destinations, predicate operands `pn8..pn15`, register-offset addressing, and base-plus-`mul vl` immediates. Important visible details are the destination register spacing patterns (`z0,z8` and `z0,z4,z8,z12`) and the absence of explicit negative tests in this file. Integration-wise it exercises the specialized SME2 gather-style load syntax and is brittle because addressing and register-group encodings are hand-expanded.
