# Research: sources/llvm-project/llvm/test/MC/RISCV/print-imm-hex.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/print-imm-hex.s`
Formatting-only test for `--print-imm-hex` across asm and objdump. It covers branch offsets, load offsets, CSR immediates, and vector immediates, showing that numeric immediates switch to hex while symbolic branch targets remain symbolic in assembly; useful for understanding printer policy rather than encoding.
