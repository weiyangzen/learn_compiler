# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/sub.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/sub.s`
Purpose: covers subtraction-related integer ops: `vsub`, `vrsub`, widening subtract families `vwsub{,u}`, widening-with-wide-source `vwsub{,u}.w*`, plus borrow/subtract and saturating/averaging subtract families. Important symbols include carry/borrow forms `vsbc` and `vmsbc`, plus `vssub{,u}` and `vasub{,u}`. Integration role: this is a dense regression net for multiple subtract-adjacent opcode families and mask/carry-in operand handling. Risk/study note: the file mixes ordinary masked ops (`v0.t`) with carry-in mask ops (`v0`), which is easy to mishandle in parser/printer code.
