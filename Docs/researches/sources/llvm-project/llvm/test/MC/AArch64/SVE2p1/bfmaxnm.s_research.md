# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmaxnm.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmaxnm.s`
Positive encoding/round-trip test for `bfmaxnm`, with predicated forms and allowed `movprfx` adjacency. Feature requirement remains `+sve-b16b16`.

Study note: compare with `bfmax.s` to see opcode variation for NaN behavior while syntax stays constant. Integration role: exact encoding contract for the MC layer.
