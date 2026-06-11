# Research: sources/llvm-project/llvm/test/Object/RISCV/elf-flags.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/RISCV/elf-flags.yaml`
Purpose: checks ELF header flag round-tripping for RISC-V. Important visible flags are `EF_RISCV_RVC`, `EF_RISCV_FLOAT_ABI_DOUBLE`, `EF_RISCV_RVE`, and `EF_RISCV_TSO`, with `llvm-readobj` expected to print the combined value `0x1D` and `obj2yaml` to preserve flag order. Study note: this is a compact ABI flag-printer test rather than a section/content test.
