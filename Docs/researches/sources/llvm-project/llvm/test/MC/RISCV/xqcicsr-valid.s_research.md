# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcicsr-valid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcicsr-valid.s`
Positive encode/decode coverage for `qc.csrrwr` and `qc.csrrwri`. It confirms mnemonic printing, register naming, and raw encodings for one register form and one immediate form under `+xqcicsr`. Integration role is smoke-test coverage for the extension’s happy path. Risk: minimal operand-space sampling. Study note: this file is chiefly a proof that the custom opcodes are wired into both assembler and disassembler.
