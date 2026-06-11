# Research: sources/llvm-project/llvm/test/MC/AVR/inst-in.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-in.s`
Covers `in Rd, A` across low/high register numbers, I/O port extremes (`0`, `63`), and a symbolic operand `foo+1`. Dependencies are plain AVR MC plus relocation-printing behavior; risk is that symbolic port operands assemble but disassemble canonically as `0` with relocation context rather than preserving source syntax.
