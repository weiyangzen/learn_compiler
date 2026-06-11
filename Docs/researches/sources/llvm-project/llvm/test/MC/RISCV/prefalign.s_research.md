# Research: sources/llvm-project/llvm/test/MC/RISCV/prefalign.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/prefalign.s`
Regression for `.prefalign` in code sections. It checks that the directive computes and emits NOP padding entirely at assembly time, aligns later function bodies as expected, and does not emit `R_RISCV_ALIGN` relocations; the main study point is the distinction between resolved assembler padding and linker-managed alignment.
