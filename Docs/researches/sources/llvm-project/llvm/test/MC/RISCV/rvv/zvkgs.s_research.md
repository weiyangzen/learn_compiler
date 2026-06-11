# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvkgs.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvkgs.s`
Purpose: Positive coverage for vector-scalar GCM instructions.
Important symbols/configuration: Requires `+zve32x,+experimental-zvkgs`; tests `vghsh.vs` and `vgmul.vs`.
Dependencies/integration: Mirrors `zvkg.s` but for scalar-fed variants and the `Zvkgs` feature bit.
Risks/study notes: Compare with `zvkg.s` to see the `.vv` vs `.vs` opcode split under separate extensions.
