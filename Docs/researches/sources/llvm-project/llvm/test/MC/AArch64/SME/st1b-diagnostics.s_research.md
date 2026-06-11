# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/st1b-diagnostics.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/st1b-diagnostics.s`
- Purpose: negative tests for SME `st1b`.
- Important symbols/config: accepted tile is `za0{h,v}.b`, selector register `w12-w15`, lane `0-15`, predicate `p0-p7` with no qualifier, and unshifted `x` memory index.
- Dependencies/integration: assembler diagnostic coverage.
- Risks/study notes: contrasts directly with `ld1b-diagnostics.s`: stores reject `/z` and `/m`, which is an easy parser rule to miss.
