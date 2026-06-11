# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/frsqrte-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frsqrte-diagnostics.s`
Purpose: negative tests for reciprocal-square-root estimate `frsqrte`. Important checks reject `.b` and flag MOVPRFX-following use as unpredictable. Integration role: validates non-predicated unary estimate rules and prefix restrictions. Risks/study notes: same MOVPRFX incompatibility pattern as `frecpe`.
