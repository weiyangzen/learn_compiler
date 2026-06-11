# Research: sources/llvm-project/llvm/test/MC/AArch64/trbe-sysreg-diag.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/trbe-sysreg-diag.s`
Purpose: negative test that the TRBE ID register is read-only.
Important symbols/configuration: invalid `msr TRBIDR_EL1, x0`.
Dependencies/integration: system register access permission gating for TRBE.
Risks/study notes: complements the positive TRBE file by pinning RO behavior.
