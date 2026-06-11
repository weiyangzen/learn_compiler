# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzicbop-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzicbop-valid.s`
Purpose: positive tests for `prefetch.i/r/w` and their relationship to `ori`. Important symbols/config: offsets at `-2048` and `2016`, note that prefetch hints are always available even without `+zicbop`, and objdump should decode certain `ori x0, rs1, imm` patterns back as `prefetch.*`. Dependencies/integration: covers assembler acceptance, alias-like disassembly, and coexistence with ordinary `ori`; risk/study note: disassembly policy is subtle and called out by the inline FIXME.
