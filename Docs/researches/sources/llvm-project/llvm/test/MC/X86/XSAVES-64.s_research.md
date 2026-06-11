# Research: sources/llvm-project/llvm/test/MC/X86/XSAVES-64.s

Source group: `group-006960-f22883c058db`
Grouped report: `Docs/researches/groups/group-006960-f22883c058db_research.md`

## `sources/llvm-project/llvm/test/MC/X86/XSAVES-64.s`
- Purpose: 64-bit encoding checks for `xsaves`, `xrstors`, and their `*64` aliases.
- Important symbols/configuration: REX.W aliasing plus plain forms, with absolute and SIB memory addressing.
- Integration role: guards 64-bit spelling/encoding behavior for supervisor XSAVE instructions.
- Risks/study notes: only positive cases are visible.
