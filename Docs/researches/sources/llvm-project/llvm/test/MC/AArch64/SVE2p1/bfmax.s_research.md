# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmax.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmax.s`
Positive encoding file for predicated `bfmax`, with legal `movprfx` patterns and representative low/high register cases. Uses `+sve-b16b16` with both SVE2 and SME2 test matrices.

Study note: structurally identical to `bfmin/bfmaxnm/bfminnm`; only opcode bits differ. Integration role is golden-byte regression coverage.
