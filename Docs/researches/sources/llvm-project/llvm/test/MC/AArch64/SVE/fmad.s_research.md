# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fmad.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmad.s`
- Positive encoding/disassembly coverage for predicated `fmad` in `.h/.s/.d`.
- Standard `CHECK-*` harness plus `movprfx` compatibility tests verify both opcode emission and legal prefix sequencing.
- Risk area: `fmad`, `fmla`, and `fmsb` are structurally similar, so explicit per-opcode coverage prevents decoder aliasing mistakes.
