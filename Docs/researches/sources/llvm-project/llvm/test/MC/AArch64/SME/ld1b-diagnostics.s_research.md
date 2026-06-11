# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/ld1b-diagnostics.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/ld1b-diagnostics.s`
- Purpose: negative parser/semantic tests for SME `ld1b`.
- Important symbols/config: checks tile shape (`za0h.b`/`za0v.b` only), `w12-w15` row selector, lane range `0-15`, `p0-p7` with `/z`, and base/index memory operand forms.
- Dependencies/integration: exercises assembler diagnostics through `not llvm-mc ... | FileCheck`.
- Risks/study notes: diagnostics are string-exact and therefore brittle to wording changes; this file is the contract for byte-load operand validation.
