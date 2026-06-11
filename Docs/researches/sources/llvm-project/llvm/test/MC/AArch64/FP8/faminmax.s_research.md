# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8/faminmax.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/faminmax.s`
Purpose: positive encoding/disassembly test for vector FP8 `famax` and `famin` across `.4h/.8h/.2s/.4s/.2d`. Important checks cover feature gating, unknown decoding without `+faminmax`, and round-trip re-encoding. Dependencies/integration: `llvm-mc`, `llvm-objdump`. Risks/study notes: broad matrix; best file for opcode coverage of this feature.
