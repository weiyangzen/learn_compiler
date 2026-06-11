# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zbs-aliases-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zbs-aliases-valid.s`
Alias and `li` lowering test for RV64 `Zbs`, mapping bit-set/clear/invert/extract with immediates to `b* i` canonical forms and showing constant synthesis through `bseti/bclri`. It is valuable for disassembler spelling and assembler immediate-folding behavior.
