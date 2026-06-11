# Research: sources/llvm-project/llvm/test/MC/X86/XSAVES-32.s

Source group: `group-006960-f22883c058db`
Grouped report: `Docs/researches/groups/group-006960-f22883c058db_research.md`

## `sources/llvm-project/llvm/test/MC/X86/XSAVES-32.s`
- Purpose: i386 encoding checks for supervisor-state save/restore forms `xsaves` and `xrstors`.
- Important symbols/configuration: fixed memory-only operands, absolute/base/indexed address patterns, and signed displacements.
- Integration role: validates MC encoding for XSAVES/XRSTORS in 32-bit mode.
- Risks/study notes: concise smoke test, not a semantic test.
