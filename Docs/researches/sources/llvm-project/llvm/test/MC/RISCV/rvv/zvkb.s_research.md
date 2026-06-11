# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvkb.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvkb.s`
Purpose: Positive coverage for vector crypto-oriented bit-manipulation instructions.
Important symbols/configuration: Requires `+zve32x,+zvkb`; covers `vandn`, `vbrev8.v`, `vrev8.v`, `vrol`, `vror`, and `vror.vi`, all masked.
Dependencies/integration: Tests gating to `Zvkb`, encoding, and canonical disassembly.
Risks/study notes: `vror.vi` immediate `33` is useful for studying how element-width-relative shift immediates are represented textually vs encoded.
