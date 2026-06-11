# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fmsb.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmsb.s`
- Positive encoding/disassembly coverage for predicated `fmsb` in `.h/.s/.d`.
- Standard harness also verifies legal `movprfx` prefixing and unknown decode behavior without SVE.
- Study note: paired with `fmad.s`, this is a compact opcode-family regression test for fused multiply operations.
