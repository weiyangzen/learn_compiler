# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32c-invalid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32c-invalid.s`
Negative MC test for RV32 compressed integer instructions under `+c` and `+zca`. It validates register-class rules (`GPRC`, `GPRNoX0`, `GPRNoX2`, `SP`) and immediate classes (`uimmlog2xlenn`, `simm6`, `c_lui_imm`, offset forms), integrating as parser/validator coverage; main risk is brittleness from exact error text and column-sensitive `FileCheck`.
