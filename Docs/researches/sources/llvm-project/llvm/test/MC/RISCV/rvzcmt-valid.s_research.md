# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzcmt-valid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzcmt-valid.s`
Purpose: Positive coverage for compressed table-jump instructions.
Important symbols/configuration: Requires `+zcmt`; tests `cm.jt 1` and `cm.jalt 32`, with missing-extension diagnostics on bare targets.
Dependencies/integration: Minimal opcode smoke test for `Zcmt`.
Risks/study notes: The chosen immediates hit the low end of each valid range and pair naturally with the invalid file.
