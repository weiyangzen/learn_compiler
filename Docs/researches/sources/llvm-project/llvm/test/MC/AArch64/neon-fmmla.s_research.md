# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-fmmla.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-fmmla.s`
Purpose: positive encoding/disassembly/feature-gating test for FP16 `fmmla v?.8h, v?.8h, v?.8h`. Important config is `+f16mm` plus the same round-trip and unknown-opcode checks used in other recent extension tests. Integration role is ensuring MC and objdump agree on the FP16 matrix multiply opcode family; risk is mostly that only self-register patterns are sampled. Study note: the opcode pattern differs from H-to-S mostly in arrangement bits, making this a good companion for manual bitfield comparison.
