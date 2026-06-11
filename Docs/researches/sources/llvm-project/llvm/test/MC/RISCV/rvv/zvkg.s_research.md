# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvkg.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvkg.s`
Purpose: Positive coverage for vector GCM instructions.
Important symbols/configuration: Uses `+zve32x,+zvkg`; tests `vghsh.vv` and `vgmul.vv`.
Dependencies/integration: Minimal feature-gate/encoding/objdump coverage for the `Zvkg` extension.
Risks/study notes: Small file; it mainly documents opcode existence and exact gating message.
