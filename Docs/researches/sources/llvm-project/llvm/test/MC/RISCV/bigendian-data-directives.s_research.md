# Research: sources/llvm-project/llvm/test/MC/RISCV/bigendian-data-directives.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/bigendian-data-directives.s`
Purpose: validates that big-endian RISC-V affects `.half/.word/.long/.quad` data byte order, contrasting with little-endian outputs. Important symbol is `byte_data`; checks compare raw `.data` section contents on `riscv32be`, `riscv64be`, `riscv32`, and `riscv64`. Integration role: data-layout endian test complementary to the instruction-endian fixup test. Risk/study note: `.byte` entries remain invariant, making the mixed directive block a clean visual reference.
