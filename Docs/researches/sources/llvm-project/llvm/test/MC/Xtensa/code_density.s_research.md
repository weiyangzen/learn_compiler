# Research: sources/llvm-project/llvm/test/MC/Xtensa/code_density.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/Xtensa/code_density.s`
This positive `+density` suite covers compressed Xtensa instructions such as `add.n`, `addi.n`, `beqz.n`, `bnez.n`, `ill.n`, `l32i.n`, `mov.n`, `movi.n`, `nop.n`, `ret.n`, and `s32i.n`. It exercises the reduced-width formats (`RRRN`, `RI6`, `RI7`) and a forward label fixup for compressed branches. Integration role: compressed ISA encoding and feature gating. Study note: this is the right entry point for understanding Xtensa code-density mnemonics and format names.
