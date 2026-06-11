# Research: sources/llvm-project/llvm/test/MC/RISCV/lit.local.cfg

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/lit.local.cfg`
Directory-level lit gate: if `RISCV` is not in `config.root.targets`, the whole test directory is marked unsupported. It has no encoding logic, but it is the configuration dependency that prevents false failures when LLVM is built without the RISC-V backend.
