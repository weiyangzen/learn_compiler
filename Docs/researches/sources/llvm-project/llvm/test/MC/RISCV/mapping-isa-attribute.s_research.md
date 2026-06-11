# Research: sources/llvm-project/llvm/test/MC/RISCV/mapping-isa-attribute.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/mapping-isa-attribute.s`
Checks that `.attribute 5` (`Tag_RISCV_arch`) updates the pending initial ISA mapping symbol before the first instruction is emitted. The long `rv64...v...zve...zvl...` arch string is the important configuration input, and the integration point is the coupling between ELF arch attributes and `$x<ISA>` symbol generation.
