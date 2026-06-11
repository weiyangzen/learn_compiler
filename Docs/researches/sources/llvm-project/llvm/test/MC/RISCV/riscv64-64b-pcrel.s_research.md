# Research: sources/llvm-project/llvm/test/MC/RISCV/riscv64-64b-pcrel.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/riscv64-64b-pcrel.s`
ELF64 relocation decomposition tests for section-relative arithmetic on alloc and nonalloc sections. It validates when LLVM emits `ADD64/SUB64` or `ADD32/SUB32`, and explicitly guards cases like `.debug_aranges` and `.apple_types` where linkers/tools expect fully resolved values instead of RISC-V add/sub relocations; this is a tooling-compatibility regression more than an instruction test.
