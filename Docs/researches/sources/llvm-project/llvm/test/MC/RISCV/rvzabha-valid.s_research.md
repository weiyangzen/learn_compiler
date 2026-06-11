# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzabha-valid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzabha-valid.s`
Purpose: Positive coverage for byte and halfword AMOs introduced by `Zabha`.
Important symbols/configuration: Requires `+a,+zabha`; covers `.b` and `.h` AMO families across all operations and AQ/RL suffix combinations.
Dependencies/integration: Extends the standard AMO opcode matrix to subword widths and verifies disassembly on both XLENs.
Risks/study notes: Structurally mirrors `rvzaamo-valid.s`; good for comparing width encoding changes.
