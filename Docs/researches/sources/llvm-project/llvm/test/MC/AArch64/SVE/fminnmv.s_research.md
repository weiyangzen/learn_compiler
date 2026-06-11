# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fminnmv.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fminnmv.s`
- Positive reduction-form coverage for `fminnmv h/s/d`.
- Standard checks validate feature gating, encoding bytes, and unknown disassembly when SVE decoding is disabled.
- Study note: reduction instructions are concise in syntax but easy to misparse; this file is a compact reference.
