# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/vec-logic-read-after-ld-2.s

Source group: `group-007095-c2d6ab003854`
Grouped report: `Docs/researches/groups/group-007095-c2d6ab003854_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/vec-logic-read-after-ld-2.s`
- Purpose: YMM-width counterpart to the XMM read-after-load test above.
- Important configuration: same `-iterations=1 -timeline -resource-pressure=false`.
- Important symbols/data: both `vaddps` and `vandps` become 2-uop YMM instructions, but total cycles and timeline shape stay the same as the XMM case.
- Dependencies/integration: checks that widening to YMM changes uop decomposition without changing the modeled dependency-critical timing for this pattern.
- Risks/study notes: this file is mainly comparative; if timing diverges from the XMM case, that points to width-specific dependency modeling changes.
