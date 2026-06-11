# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zmmul-invalid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zmmul-invalid.s`
Negative test proving `Zmmul` does not admit division/remainder word instructions: `divw`, `divuw`, `remw`, `remuw` must still require full `M`. This is an important extension-separation file for toolchain feature gating.
