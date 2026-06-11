# Research: sources/llvm-project/llvm/test/MC/Disassembler/RISCV/riscv-mapping-symbols.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/Disassembler/RISCV/riscv-mapping-symbols.s`
Purpose: ensures RISC-V disassembly respects mapping between code and data so a literal `.word` in the middle is not decoded as instructions. Important content is `nop`, `.word 0x55555555`, `.word foo`, `nop`; integration is objdump/disassembler section-stream interpretation, with risk around losing mapping-symbol context.
