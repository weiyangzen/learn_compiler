# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32-only-csr-names.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32-only-csr-names.s`
Negative companion to the rv32 CSR files. It asserts that many `*h` and other rv32-only CSR names produce an “RV32 only” error on `riscv64`, so its integration role is the architecture-availability metadata attached to the CSR name table.
