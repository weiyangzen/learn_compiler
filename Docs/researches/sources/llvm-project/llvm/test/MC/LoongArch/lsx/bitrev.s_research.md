# Research: sources/llvm-project/llvm/test/MC/LoongArch/lsx/bitrev.s

Source group: `group-006917-cca969e988af`
Grouped report: `Docs/researches/groups/group-006917-cca969e988af_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/bitrev.s`
Purpose: MC encoding/disassembly coverage for LSX vector bit-reverse ops, both register forms (`vbitrev.{b,h,w,d}`) and immediate forms (`vbitrevi.{b,h,w,d}`). It depends on `llvm-mc`, `llvm-objdump`, and `FileCheck`; integration-wise it proves mnemonic parsing plus exact opcode bytes, with study value in the element-width-specific immediate ranges that are validated more exhaustively in `invalid-imm.s`.
