# Research: sources/llvm-project/llvm/test/MC/AArch64/trbe-sysreg.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/trbe-sysreg.s`
Purpose: positive TRBE system register encoding coverage.
Important symbols/configuration: readable regs `TRBLIMITR_EL1`..`TRBIDR_EL1`; writable subset excludes `TRBIDR_EL1`.
Dependencies/integration: checks both `mrs` and `msr` encodings for the TRBE sysreg block.
Risks/study notes: good compact map of RO vs RW TRBE registers.
