# Research: sources/llvm-project/llvm/test/MC/ARM/neon-table-encoding.s

Source group: `group-006908-315ad755b6f6`
Grouped report: `Docs/researches/groups/group-006908-315ad755b6f6_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neon-table-encoding.s`
Purpose: verifies table lookup instructions `vtbl.8` and `vtbx.8` with table sizes from 1 to 4 `d` registers. Important symbols/config: concise `RUN` plus exact byte checks; the visible syntax stresses brace-enclosed register lists and the differing overwrite semantics between `vtbl` and `vtbx`. Dependencies/integration: depends on parser support for NEON table register lists and correct encoding of list length. Risks/study notes: small surface area but these instructions use unusual operand structures, so this file is a good parser/encoder regression anchor.
