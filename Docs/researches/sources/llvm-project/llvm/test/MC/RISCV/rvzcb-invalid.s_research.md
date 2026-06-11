# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzcb-invalid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzcb-invalid.s`
Purpose: Negative immediate-range tests for compressed basic bit-manipulation loads/stores.
Important symbols/configuration: Uses `+zcb`; checks `c.lbu`, `c.lhu`, `c.lh`, `c.sb`, `c.sh` reject out-of-range immediates.
Dependencies/integration: Assembler immediate constraint validation for compressed formats.
Risks/study notes: Error messages distinguish full ranges from discrete allowed sets, which reflects exact compressed encoding structure.
