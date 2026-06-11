# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzcmt-invalid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzcmt-invalid.s`
Purpose: Negative immediate-range tests for compressed table-jump instructions.
Important symbols/configuration: Uses `+zcmt`; checks `cm.jt` range `[0,31]` and `cm.jalt` range `[32,255]`.
Dependencies/integration: Immediate constraint validation for code-size-reduction jump-table opcodes.
Risks/study notes: The split ranges imply disjoint opcode spaces for non-linking vs linking table jumps.
