# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvlsseg-invalid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvlsseg-invalid.s`
Purpose: Negative overlap tests for indexed segment vector loads.
Important symbols/configuration: Uses only `+v`; covers `vluxseg*ei*` and `vloxseg*ei*` across NF=2..8 and various index widths, with index vector groups overlapping destination groups.
Dependencies/integration: Stress-tests assembler overlap logic for segment load destination register groups versus index source groups.
Risks/study notes: This is a dense edge-case file. It shows overlap legality depends on both segment count and index vector starting register.
