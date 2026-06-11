# Research: sources/llvm-project/llvm/test/MC/RISCV/option-rvc.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/option-rvc.s`
Core compression toggle test for `.option rvc`/`.option norvc` on rv32/rv64. It uses two `addi` forms that become `c.mv` and `c.addi4spn` when C is enabled, checking both alias and no-alias printers; the main dependency is the current active feature set in the assembler.
